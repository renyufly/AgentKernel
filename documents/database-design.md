# AgentKernel 数据库设计

面向 Phase 3 的 PostgreSQL 逻辑设计。Go Runtime 在 Phase 1 使用内存存储验证任务与步骤提交语义，Phase 3 接入 pgx/pgxpool 和版本化 SQL 迁移。HTTP 与 gRPC 共用 Go 任务服务和同一套事务。Python 适配器通过 RPC 返回单次调用结果，由 Go 写入预算、意图和快照。状态规则见 [任务状态机](task-state-machine.md)，操作契约见 [模块接口](module-interfaces.md)。 [pgxpool 文档](https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool)

## 1. 数据模型

```mermaid
erDiagram
    TASKS ||--|{ CHECKPOINTS : stores
    TASKS ||--o{ TOOL_CALLS : dispatches
    TASKS ||--o{ MODEL_ATTEMPTS : reserves
    TASKS ||--|{ EVENTS : emits
```

时间字段使用 `timestamptz`，对外统一 UTC。任务 ID 使用 UUID。身份、状态、游标和时间用原生列，应用输入、模型消息及小型结果用有版本的 JSONB。下表给出逻辑字段，迁移脚本在 Phase 3 实现。

| 表及主键 | 字段、类型和约束 |
| --- | --- |
| `tasks`，`id` | `request_key` 唯一且必填，`input_hash`、`agent_type`、`input`、`budget`、可空 `output` 与 `error`。含 `status`、`step`、`last_event_seq`、`attempt`、`epoch`、`owner`、`lease_until`、`next_run_at`、`cancel_requested`、`rounds_started`、`model_attempt_count`、`tokens_charged`、`tokens_reserved`。时间列含 `created_at`、`started_at`、`deadline_at`、`finished_at` |
| `checkpoints`，`(task_id, step)` | `schema_version`、消息、下一动作、提交时的用量摘要、可空 `workspace_ref`、创建时间。工作区引用包含基准提交、累计 diff、摘要及格式版本，限制大小 |
| `tool_calls`，`(task_id, step, ordinal)` | `step` 是目标步骤，首版 `ordinal=0`。含稳定 `call_id`、引发调用的模型尝试编号、工具名、规范化参数及摘要、重放类别、幂等键、调用状态、有限结果或错误、派发次数、最近派发代次和时间戳 |
| `model_attempts`，`(task_id, attempt_no)` | 记录轮号、目标步骤、租约代次、模型标识、预留 Token、实际用量、结算状态、错误类别和开始/结束时间。保存任务级预算在进程退出后的扣减证据 |
| `events`，`(task_id, seq)` | 记录 `step`、`epoch`、可选 `call_id`、事件类型、时间、耗时、脱敏载荷及载荷版本。按 `seq` 游标分页 |

子表均有 task_id 外键，工具意图引用同任务的已结算模型尝试。步骤 0 与任务同事务创建。 `tasks.step` 指向最高已提交检查点，这一跨表不变量通过事务和集成测试保证。执行计数非负，Running 必须有 owner 和 lease_until，其他状态清空这两个字段，终态必须有 finished_at。事件序号在任务行锁内递增，按任务单独排序。

**索引。** 待调度任务用 `(next_run_at, id)` 部分索引覆盖 Pending 和 Retrying。运行中的 `(lease_until, id)` 部分索引用于批量回收。用模型尝试和工具调用的复合主键读取当前未决记录。Phase 3 接口按任务 ID 查询或按步骤游标分页。压测时检查实际查询计划，再决定是否加索引。

## 2. 事务与并发

选择 `READ COMMITTED`。所有任务级写操作先锁任务行，之后才更新该任务子表。跨表读取采用单个一致查询或持有任务行锁的短事务。锁内执行数据库写入和状态校验，模型、Docker 与文件 I/O 在事务外完成。 [PostgreSQL 事务隔离文档](https://www.postgresql.org/docs/18/transaction-iso.html)

| 操作 | 同事务行为 |
| --- | --- |
| 提交任务 | HTTP 与 gRPC 复用全局唯一的 request_key。领域默认值填充后，对规范化的 agent_type、输入及预算计算摘要并比较。相同返回已存记录，冲突由传输层映射为 HTTP 409 或 gRPC `ALREADY_EXISTS`。首个提交同时写 step 0、可领取时间与创建事件 |
| 领取 | 按 next_run_at、id 选一条到期候选，用 `FOR UPDATE SKIP LOCKED` 锁定。锁内复核状态、截止时间、剩余尝试次数与取消标记。有效时 `attempt` 和 `epoch` 加一，设 owner、lease_until、Running，记录领取。首次领取设置 started_at 与 deadline_at |
| 续租 | 锁后读取数据库当前时间。校验 Running、owner、epoch 和 lease_until 严格晚于当前时间，再续租。发现取消时告知 Worker 收尾 |
| 预留模型或派发工具 | 校验当前代次、步号、取消与截止时间。模型尝试与计数一起落库。首次工具派发前结算模型用量并写意图，每次派发前更新派发记录，均先提交再调用 |
| 步骤提交 | 执行权和预期步号通过后，写目标步的检查点、必要的模型结算或工具观察、步骤事件与任务指针。最终答案同时设置 Succeeded、结果及结束时间，清除租约 |
| 取消、失败、回收 | 锁同一任务行并重新判定，关闭或保留未决记录、更新状态和事件。回收器按批选择到期租约，复核后再改变状态。超过截止时间的排队任务同样由领取路径或定期扫描收尾 |
| 人工处置 | 锁定 NeedsReview 任务，记录操作者、核对依据与调用处置，保存审计事件。满足恢复条件时原子转 Pending |

领取时跳过已锁记录，排序只提供近似 FIFO。过期判定使用拿到行锁之后采样的 `clock_timestamp()`。事务开始时间可能早于竞争锁的等待结束时间。 [PostgreSQL SELECT 文档](https://www.postgresql.org/docs/18/sql-select.html#SQL-FOR-UPDATE-SHARE) · [PostgreSQL 时间函数文档](https://www.postgresql.org/docs/18/functions-datetime.html#FUNCTIONS-DATETIME-CURRENT)

步骤事务失败时整体回滚。连接断开导致提交结果未知时，执行者重新读取任务、检查点和操作记录。已提交的目标步从下一步继续。仍有未决工具意图则走恢复规则。无法重新读取时停止派发，交由接管路径处理。

## 3. Checkpoint 与工具调用

| 调用状态 | 含义与接管行为 |
| --- | --- |
| `Prepared` | 意图已提交。派发次数为零时可确认调用尚未发出。否则可能已发出且无回执，读取固定版本、重建工作区、使用原幂等键或暂停核对取决于工具声明 |
| `Committed` | 工具观察和 Checkpoint 已同事务写入。继续下一步 |
| `Unknown` | 当前无法核对副作用，记录失败窗口和调用证据。人工确认后按下述规则处置 |
| `Abandoned` | 任务终止后不再派发。若存在不确定副作用，保留 Unknown 和审计记录供回溯 |

稳定调用 ID 由 task_id、目标 step 和 ordinal 派生，跨代次保持一致。工作区重建使用已提交的最高 step，校验基准及补丁摘要。旧容器的目录与内存回执不参与恢复。人工确认操作未发生时可将意图重新置为 Prepared。已发生且能补齐观察时保存核对结果，下一次领取直接提交该观察和适用的状态更新。证据不足时保持 NeedsReview。正常终止时关闭无后果的未决调用并保留历史。

## 4. 预算与模型尝试

模型尝试是任务级账本的组成部分。模型请求前在任务行锁内登记调用次数及预留 Token。新轮首次请求增加轮次，同轮网络重试只增加尝试次数。接管时由引擎依据已存尝试记录恢复轮内计数，优先执行已保存的工具意图。回收时结算失联模型尝试，将预留转为保守扣减并标记实际用量未知，避免重启后恢复额度。排队重试不重置任何计数或截止时间。

- 预留量使用输入用量估计加本次输出上限，须在剩余额度内。已知用量以实际值结算并释放预留。明确无计费时释放预留，未知时保守扣减。
- 实际使用可能超过估计，已产生用量完整记录。若因此耗尽预算，只保存本轮结果或停止原因，禁止派发后续模型请求。评测中分别统计实测用量与保守扣减。
- Checkpoint 的累计用量只记录提交时视图。恢复以 tasks 当前账本及模型尝试明细为准。外部收费的强保证取决于供应商请求上限及计费机制。

## 5. 验证矩阵

| 场景 | 数据断言 |
| --- | --- |
| HTTP 与 gRPC 使用相同提交键并发请求 | 只生成一个任务、一份 step 0 和一组创建事件。等价输入都返回同一任务 ID，语义不同时只有一方创建成功 |
| 两 Worker 抢同一任务 | 单一合法代次成功领取。失效代次无法续租或提交步骤 |
| 工具执行前后、提交前后分别注入退出 | 已提交步骤严格递增。接管保持调用 ID 和预算，未决调用按类别处置 |
| 数据库提交结果未知 | 分别模拟提交成功但回执丢失，以及未提交便断线。恢复后检查最新 step、Checkpoint 和工具记录。已提交补丁不重放，未提交调用按重放类别处理，步骤、观察和事件无部分提交 |
| 取消与最终提交竞争 | 以任务行锁内提交顺序为准。取消先接受时无 Succeeded，成功已提交时状态保持 |
| 超时模型响应丢失 | 尝试记录可见，恢复不会退还未知额度 |
| 过期代次资源回收 | 按任务和代次追溯清理事件。过期资源最终清理，持有效租约的当前代次资源保留。数据库不可用期间暂停批量清理 |
| 快照损坏或版本未知 | 任务记录明确错误和最后有效 step，避免默默重建错误版本 |

Phase 3 的 Go 集成测试使用真实 PostgreSQL 的独立测试库验证行锁与事务。版本化 SQL 迁移先在空库执行，再以旧快照版本和回滚场景校验兼容边界。数据库保存运行内部载荷，对外轨迹只使用脱敏事件投影。
