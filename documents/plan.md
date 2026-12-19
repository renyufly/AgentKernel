# AgentKernel 开发计划

**目标**：让一个 Coding Agent 在固定版本的 Python 仓库中定位问题、生成补丁并运行测试。即使 Worker 在编辑后退出，另一个 Worker 也能恢复工作区并继续验证，且不会重复应用已提交的补丁。

当前处于规划阶段。下文的命令、接口、样本量和验收场景均为设计目标，尚无实测结果。

## 1. 求职方向与交付物

| 投递方向 | 要回答的技术问题 | 面试可展示的证据 |
| --- | --- | --- |
| Agent Infra / Runtime 后端 | 谁能推进状态？进程退出后如何恢复？哪些操作不能重试？ | 双 Worker 故障演示、数据库不变量断言、恢复耗时分布、一次失败复盘 |
| Agent 开发 / Coding Agent | 如何选取代码上下文？测试反馈能否提高修复率？多花了多少 Token？ | 同一任务的两条执行轨迹、可应用的 diff、独立验收测试、逐题对照表 |

岗位样本涉及沙箱、工具调用和调度，以及真实仓库工具链、轨迹分析与评测。项目以可信单租户环境下的 Agent 运行时与代码修复为主线，功能范围和面试证据见 [架构设计](architecture.md)。 [腾讯云 Agent Runtime 招聘帖](https://ac.nowcoder.com/discuss/1679937) · [Kimi Code 团队招聘说明](https://github.com/MoonshotAI/kimi-code/issues/2628)

**阶段取舍**：Phase 1–2 完成 Go Runtime 上可评测的 Coding Agent，Phase 3 补齐持久化执行、并发调度及任务服务，Phase 4 产出可复现实验。投 Agent 开发时优先展示 Phase 2 的真实案例，投 Infra 时优先展示 Phase 3 的故障实验。进阶课题每次只选一个。

## 2. 架构与模块边界

```mermaid
flowchart TD
    CLI[Go CLI] --> Loop[Go Agent Loop]
    API[Go HTTP 与 gRPC 任务服务] --> DB[(PostgreSQL)]
    Worker[Go Worker 与调度器] --> DB
    Worker --> Loop
    Coding[Coding Agent 策略与工具定义] -->|通过入口注入| Loop
    Loop -->|gRPC AdapterService| Python[Python SDK 接入模型和工具]
    Loop --> Tools[工具注册与执行]
    Tools --> Sandbox[任务独立工作区与 Docker]
    Loop --> Store[步骤与事件存储接口]
    Store --> DB
    Store --> Memory[本地内存实现]
```

Go CLI 和 Worker 共用执行引擎。Go 持有 Agent Loop、状态机、预算、Checkpoint、恢复、调度及任务 API。入口负责装配，`internal/runtime` 不导入 Coding Agent 应用包。Python SDK 用少量手写代码把模型和工具 handler 暴露给 Go。Go 可以独立使用内置 Mock，跨语言演示复用同一个引擎。

| 接口 | 契约 |
| --- | --- |
| Go `AgentPolicy.BuildContext` | 应用选择提示词、可用工具和相关片段，Runtime 检查预算和输出大小 |
| Go `ModelProvider.Generate` 与 `ToolExecutor.Execute` | 运行内置适配器，或通过 gRPC 调用 Python handler。Go 校验响应、参数、授权、截止时间和输出 |
| Go `RunStore.CommitStep` 与 `Scheduler.Claim` | 原子提交步骤、快照和事件，或领取到期任务并授予租约 |
| Go `Sandbox.Open` | 按版本重建工作区，负责容器和临时文件生命周期 |

## 3. 技术选型与取舍

- Go 自研 Loop、状态机、调度与恢复。使用 Go Modules、`context.Context`、有界 Worker 池、`log/slog` 和 `go test`。HTTP 使用 `net/http`，gRPC 使用 grpc-go 和 Protobuf。
- Python SDK 使用 grpcio 和 Protobuf 生成代码，手写部分以约 200–400 行为目标。提供 `Generate` 与 `ExecuteTool` 的接入包装，以及 OpenAI 兼容模型和 Echo 工具示例。Go 统一控制重试判断、工具授权、调用记录、持久化和取消信号。
- Phase 2 引入 Docker 和本地关键词搜索。工具调用与测试结果先写结构化 JSONL，便于按步骤复盘。出现定位失败后再评估 AST 或混合检索。
- Phase 3 使用 PostgreSQL、pgx/pgxpool 和版本化 SQL 迁移。数据库是唯一任务事实源。HTTP 和 gRPC 任务入口调用同一个 Go 任务服务。数据库轮询会增加查询成本，测出瓶颈后再评估 Redis Streams 与事务发件箱。
- Phase 4 按需接入 OpenTelemetry、Prometheus 和 Docker Compose。优先保证脚本可以导出原始数据，再考虑 Grafana。

## 4. Runtime 核心设计

### 4.1 执行循环与预算

1. 加载最近提交的状态，检查取消、截止时间、剩余轮次和 Token。
2. 保留任务约束与最近失败信息，限制历史和工具输出。派发前分别检查单次模型上下文窗口与任务累计 Token 额度。
3. 校验模型的结构化响应。最终答案结束执行，工具请求先记录调用意图再执行。
4. 将工具结果或可纠正错误写回上下文，提交快照与事件，进入下一轮。

429 和暂时性网络错误采用有上限的退避重试，重试计入总时间和调用次数。无权限、不可解析的快照或预算耗尽时记录失败原因。模型调用前限制输出上限，调用后记录实际用量。响应丢失时标注用量未知，不能保证供应商只计费一次。

### 4.2 任务状态机与 API

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Running: 领取租约
    Running --> Succeeded: 提交最终输出
    Running --> Failed: 不可恢复或预算耗尽
    Running --> Retrying: 可重试错误或租约过期
    Retrying --> Running: 到期后重新领取
    Pending --> Failed: 恢复窗口耗尽
    Retrying --> Failed: 重试窗口耗尽
    Running --> NeedsReview: 副作用结果未知
    NeedsReview --> Pending: 人工核对并保存处置决定
    Pending --> Cancelled
    Retrying --> Cancelled
    Running --> Cancelled: 安全边界确认
    NeedsReview --> Cancelled
    Succeeded --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

终态不可逆。`Succeeded` 表示引擎正常返回，补丁是否正确由独立评测判定。运行中取消先持久化 `cancel_requested`，下一次调度或提交时优先检查，拒绝继续派发或覆盖为成功。租约过期时由回收器处理取消和未决调用，保留未知副作用记录。取消无法撤销已发生的外部操作。

Phase 3 的 HTTP 任务接口提供 `POST /tasks`、`GET /tasks/{id}`、`GET /tasks/{id}/steps`、`POST /tasks/{id}/cancel`。gRPC `TaskService` 提供对应方法及相同状态语义。独立的 gRPC `AdapterService` 自 Phase 1 起用于 Go 调用 Python 模型和工具。相同提交键和相同输入返回原任务，HTTP 输入冲突返回 409。SSE、暂停和恢复 API 待核心路径稳定后再做。

### 4.3 数据与并发控制

| 表 | 核心字段与约束 |
| --- | --- |
| `tasks` | 主键 id，唯一 request_key，input_hash、agent_type、input、output、status、step、budget、attempt、next_run_at、owner、epoch、lease_until、cancel_requested、error、时间戳 |
| `checkpoints` | 主键 (task_id, step)，schema_version、消息、累计用量、下一动作、workspace_ref |
| `tool_calls` | 主键 (task_id, step, ordinal)，工具名、规范化参数及摘要、幂等键、执行状态、结果引用 |
| `model_attempts` | 主键 (task_id, attempt_no)，目标步骤、轮次、代次、Token 预留、实际用量与结算状态 |
| `events` | 主键 (task_id, seq)，step、epoch、事件类型、时间、耗时、脱敏元数据 |

子表通过 task_id 关联任务。分别为待调度任务和运行中任务建立到期查询的部分索引。表字段、索引和事务边界以 [数据库设计](database-design.md) 为准。

- 短事务内用 `FOR UPDATE SKIP LOCKED` 领取到期任务，递增 epoch 并设置租约。模型和工具调用在事务外执行。分别限制 Worker、模型和沙箱并发。
- 续租和写入均校验 Running、owner、epoch 与数据库时钟下的租约有效期。步骤提交另校验预期 step，更新失败则回滚整个事务。旧 Worker 即使复活也不能提交。
- 回收器在锁内复核过期条件，按取消、未决副作用、重试上限决定去向。重试沿用原预算和已提交步骤。数据库约束只能防止重复提交，无法阻止已经发出的外部调用。

### 4.4 Checkpoint 与工具副作用

执行语义按至少一次尝试设计。每次调用前持久化工具名、参数和稳定调用 ID，恢复时先检查未决意图，不能直接让模型重新规划该步。

| 故障窗口 | 恢复动作 |
| --- | --- |
| 步骤已提交，进程在返回前退出 | 读取最新快照，从下一步继续 |
| 只读调用已发出，结果未提交 | 在固定输入版本上重试，记录额外尝试 |
| 补丁已写入临时目录，快照未提交 | 丢弃该次工作区，用基准提交和上次已提交的累计 diff 重建，再执行已记录的编辑 |
| 外部写入结果未知 | 支持幂等键则复用原键并核对结果，否则转 NeedsReview，禁止自动重放 |

每个租约代次使用独立工作区。小型文本补丁可直接随快照入库，恢复时检查基准版本与内容摘要。已提交的工具结果、Checkpoint、任务进度和事件在同一事务生效。快照版本不兼容时明确报错，避免静默从头执行。

### 4.5 工具隔离与观测

仅运行本地可信样例。每次尝试使用独立容器，默认断网、非特权、限制 CPU、内存、进程数、执行时间和输出大小。只挂载任务副本，禁止访问宿主 Docker socket、模型密钥和评测答案。正常退出主动清理，异常退出按任务标签与租约回收。普通 Docker 容器的隔离能力不足以承诺生产级不可信代码安全。

事件按 task_id、step、call_id 和 epoch 关联，记录模型版本、工具名、耗时、错误类别、Token、重试与恢复。默认隐藏密钥、源码和完整参数。原始快照与对外展示的轨迹分开保存。

## 5. Coding Agent 与评测

输入为仓库基准提交、Issue、环境镜像、测试入口与预算。Agent 搜索代码、读取片段、提出假设、编辑、测试并根据失败信息修正。输出累计 diff、测试摘要、定位依据、停止原因和脱敏轨迹。连续出现相同补丁和相同错误时提前停止。

首版注册 `list_files`、`search_code`、`read_file`、`apply_patch`、`run_tests` 和 `git_diff`。限制可访问路径并检查符号链接，拒绝修改测试、评测器和环境配置。测试只能调用预设入口。通用 Shell、MCP 和远程工具后置。

### 5.1 如何判定修复

- 从一个可复现缺陷起步，逐步收集 5–10 个小型 Python 任务，覆盖边界条件、跨文件依赖和回归问题。注明来源、许可、基准提交和复现步骤。先用自建样例调通，再纳入公开仓库历史问题，隔离后续提交和参考补丁。
- 先在原始版本确认目标测试失败、回归测试通过。用参考修复验证评测器。冻结开发集和留出集，调试提示词仅用开发集。
- 在全新副本上应用导出的补丁，由独立评测器运行 Agent 不可见的目标测试和原有回归测试。补丁符合路径限制、目标测试转绿且无回归才算修复。无补丁、超时、超预算和运行异常均保留在分母中并分类。

### 5.2 第一组对照实验

固定任务、模型版本、采样参数、提示词主体、检索工具、总时间和 Token 上限。A 组允许搜索与阅读，提交一次补丁后结束。B 组允许在同一预算内查看公开测试反馈并修改补丁。两组最后使用同一独立评测器。该实验比较整体修复策略，无法单独分离额外编辑次数的影响。

按题配对报告修复数/总数、各自独有的成功案例、实际 Token、耗时、工具调用次数和失败原因。记录每次运行的配置、代码版本、镜像摘要与原始结果。小样本只描述观察结果。Mock 只验证执行流程，真实模型实验需显式启用并设置费用上限。未运行的项标记为未测。

## 6. 目录规划

```text
AgentKernel/
├── cmd/agentkernel/  # Go CLI、API 和 Worker 装配入口
├── internal/
│   ├── runtime/      # engine、task、tools、llm、store、scheduler、sandbox
│   ├── coding/       # 策略、提示词、代码工具、检索
│   └── transport/    # HTTP、gRPC 与领域类型转换
├── api/              # Protobuf 契约与生成入口
├── sdk/python/       # Python 适配器 SDK、示例和测试
├── evals/            # 任务清单、独立验收、对照实验
├── tests/            # 单元、集成、故障注入
├── benchmarks/       # 负载脚本与原始数据说明
├── migrations/       # 数据库迁移
├── deployments/      # 镜像与 Compose
├── documents/        # 计划、架构决策、实验报告
├── go.mod
└── README.md
```

按阶段创建需要的目录。每阶段同步更新 README、架构图、测试结果与后续计划。关键决策写明背景、备选方案、取舍和重新评估的条件。

## 7. 实施顺序与验收

### Phase 1 · 无密钥的本地执行循环

- [ ] 定义 Task、RunState、ToolCall、Observation、FinalAnswer 和错误类型。实现内存存储与合法状态转换，测试终态不可逆。
- [ ] 用 Go 实现脚本化模型、Mock 工具和注册表。验证未知工具、非法参数、超时和可纠正错误。
- [ ] 手写 Loop，接入上下文窗口、轮次、时间、Token 限制和脱敏 JSONL。测试裁剪后仍保留任务约束、超窗不派发，以及 429 退避、重试上限和取消。
- [ ] 用小型 Python 样例完成只读定位。脚本化模型先搜索符号、读取真实文件，再返回文件路径和定位依据。另用 Echo Agent 验证引擎可复用。
- [ ] 定义 gRPC AdapterService，验证 Go 调用 Python 模型与 Echo 工具。OpenAI 兼容适配器用预录响应测试。提供 Go 与 Python 依赖及离线复现说明。

**演示与验收**：计划运行 `go run ./cmd/agentkernel demo --mock` 和 `go test ./...`。核心演示不依赖 Python、数据库、Docker 或 API Key。再启动本地 Python 适配器，演示 Go 跨进程完成一次模型与工具交互。将轮次上限设为 1，断言第一步观察提交后停止发起模型调用。

### Phase 2 · 可独立验收的单机修复

- [ ] 实现任务副本、受限编辑、Docker 测试与资源回收。验收测试超时和用户取消后的清理，并准备一个初始补丁失败、读取公开测试反馈后修正的可重复样例。
- [ ] 实现独立评测器与 A/B 两种策略。接通一个真实模型，保留离线脚本化回归路径。

**演示与验收**：计划运行 `go run ./cmd/agentkernel repair --case bug-001 --mock`，导出可在干净副本复验的补丁。验证错误补丁、越界写入和测试超时都能被识别。投递 Agent 开发前，至少保存一条真实模型的完整尝试和失败分析，只有经独立验收通过才展示为自主修复成功。

### Phase 3 · 可恢复的多 Worker 执行

- [ ] 引入 Go HTTP/gRPC 任务 API、数据库迁移、有界 Worker 池、领取与续租、取消、有限重试和快照恢复。用真实 PostgreSQL 做并发测试。
- [ ] 验证跨协议提交幂等、Worker 停机后的接管和过期资源回收。覆盖模型响应丢失、补丁提交前后退出、数据库提交结果未知、旧代次迟到写入及未知外部副作用。

**演示与验收**：计划运行 `go test -tags=integration ./tests/fault_injection/...`。启动两个 Worker，在补丁提交后终止首个进程，由另一个接管并完成测试。对比无故障运行的最终 diff 和测试结果，断言已提交编辑未重放、过期写入被拒绝、临时资源最终回收。

### Phase 4 · 实验报告与面试演示

- [ ] 固定机器配置、数据库版本、Mock 延迟分布、任务数量和预热方式，在不同并发度下重复运行，记录吞吐量、排队时间、端到端 P50/P95、错误率与资源占用。分开报告终止 Worker 到接管、接管到首个新步骤提交的耗时。
- [ ] 运行第 5 节对照实验，复盘定位错误、补丁错误、测试环境异常和预算耗尽。用一个失败案例决定下一项优化。
- [ ] 发布到仓库的材料仅含可公开样例和脱敏数据。README 提供离线复现命令、两条演示路径和实验报告链接。

**演示与验收**：计划运行 `go run ./benchmarks --mock` 和 `python -m evals.runner --compare-feedback`。后者需要显式配置真实模型与费用上限。第三方能从逐次记录重新计算汇总表。Mock 压测仅反映指定模拟负载下的系统表现。

## 8. 后续进阶方向

完成核心验收后，优先从“候选”中选择有失败案例或测量依据的一项，P1、P2 依次后置。

### 8.1 Agent Infra 进阶

| 进阶模块             | 具体内容                                         | 优先级 |
| -------------------- | ------------------------------------------------ | ------ |
| Durable Execution    | 事件日志、状态版本管理、确定性回放、故障恢复语义 | 候选     |
| 高级任务调度         | 优先级队列、公平调度、租户配额、背压机制         | 候选     |
| Sandbox 优化         | 容器热池、冷启动优化、空闲回收、快照恢复         | P1     |
| LLM Gateway          | 动态模型路由、限流、熔断、故障转移               | P1     |
| Agent Memory Service | 短期记忆、长期记忆、检索与过期管理               | P1     |
| 多租户治理           | 身份认证、权限控制、资源隔离、审计               | P1     |
| 云原生部署           | Kubernetes、弹性伸缩、资源感知调度               | P2     |
| 高级隔离运行时       | gVisor、MicroVM 及相关性能对比                   | P2     |

#### 最值得深入的三个优化课题

课题 A：Agent 长任务的可靠执行

重点研究 Checkpoint、事件日志、任务租约、状态一致性、幂等工具调用，以及外部副作用的处理。

课题 B：面向 Agent 的 Sandbox 资源调度

实现 Sandbox Warm Pool，比较冷启动、热启动、资源利用率与不同并发量下的延迟。

课题 C：面向多租户的 Agent 调度

实现具有并发配额与 Token 预算的任务调度策略，比较 FIFO、优先级队列及公平调度机制。

### 8.2 Agent 开发进阶

| 进阶模块            | 具体内容                         | 优先级 |
| ------------------- | -------------------------------- | ------ |
| Code RAG            | AST 索引、混合检索、依赖关系检索 | 候选     |
| Context Engineering | 动态上下文、压缩、Token 预算管理 | 候选     |
| Eval Harness        | 自动评测、回归测试、消融实验     | 候选     |
| 自适应任务规划      | 根据执行反馈动态调整计划         | P1     |
| MCP 集成            | 动态发现和接入外部工具           | P1     |
| Skills 系统         | 可复用的领域工作流程和能力模块   | P1     |
| Human-in-the-loop   | 人工审批、修改计划、暂停恢复     | P1     |
| Agent Memory        | 跨会话经验及历史任务知识         | P2     |
| Multi-Agent         | Planner、Coder、Reviewer 协作    | P2     |

#### 最值得深入的三个优化课题

课题 A：大型代码仓库的上下文工程

研究如何用有限 Token 预算获取最相关的代码信息，避免将整个仓库直接输入模型。

课题 B：基于测试反馈的自主修复

研究如何根据编译错误和测试失败动态调整代码修复策略，同时避免 Agent 陷入无效循环。

课题 C：自动化 Agent 评测体系

建立可复现的代码修复评测流程，通过消融实验比较工具设计、上下文管理和执行策略的实际效果。

## 9. 项目验收标准

不仅要验证正常功能，还需要验证异常场景。

| 测试场景             | 预期结果                   |
| -------------------- | -------------------------- |
| 提交一个代码修复任务 | 用固定样例验证补丁及独立验收结果   |
| 同时提交多个任务     | 多 Worker 能够并发处理     |
| 执行中杀死 Worker    | 重建工作区并从有效 Checkpoint 恢复 |
| 重复投递同一任务     | 不重复推进已提交的任务状态 |
| 模型 API 返回 429    | 进行有限次数退避重试       |
| 工具执行超时         | 正确终止并反馈错误         |
| Token 预算耗尽       | 停止任务并保留执行状态     |
| 用户取消任务         | 停止后续执行并清理资源     |
| Sandbox 异常退出     | 正确记录错误并回收资源     |
| Agent 测试失败       | 根据反馈尝试重新修复       |

所有性能数据必须通过真实压测获得，不预设优化百分比，不虚构评测结果。

## 10. 推荐参考的开源项目

| 项目                                                                          | 重点学习内容                |
| ----------------------------------------------------------------------------- | --------------------------- |
| [Temporal](https://github.com/temporalio/temporal)     | Durable Execution、故障恢复 |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Agent 状态管理、Checkpoint  |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | Coding Agent、Runtime 架构  |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent)    | 工具设计、代码修复          |
| [E2B](https://github.com/e2b-dev/E2B)                  | Sandbox 生命周期管理        |
| [LiteLLM](https://github.com/BerriAI/litellm)          | 模型网关、路由、限流        |
| [SWE-bench](https://github.com/SWE-bench/SWE-bench)    | Coding Agent 评测           |

这些项目用于参考架构和设计思路，不需要完整复刻。

## 11. 详细设计

- [架构设计与各阶段必做清单](architecture.md#5-agent-runtime-必做功能清单)
- [模块与跨语言接口](module-interfaces.md)
- [数据库设计](database-design.md)
- [任务状态机](task-state-machine.md)
- [Phase 1 实施计划](phase-1-implementation-plan.md)
