# AgentKernel 模块接口设计

本文定义 Go 领域接口及 Python SDK 的 gRPC 契约。主流程见 [架构设计](architecture.md)，状态转换与存储约束分别见 [任务状态机](task-state-machine.md) 和 [数据库设计](database-design.md)。签名用于描述契约，I/O 接口的首个参数为 `context.Context`，可能失败的操作返回 `error`。

## 1. 领域对象

| 对象 | 关键内容与约束 |
| --- | --- |
| `Task` | `task_id`、`agent_type`、结构化输入、预算、状态、最近已提交的 `step`、可选结果和停止原因 |
| `RunState` | 最近已提交步骤、消息历史、下一动作、工作区引用、快照版本。执行前读取任务级最新预算账本 |
| `RunBudget` | `max_rounds`、`max_model_attempts`、`max_tokens`、总时限。模型与工具分别设单次超时，退避也占用总时限 |
| `Lease` | `task_id`、`worker_id`、`epoch`、`lease_until`。Phase 1 使用单进程执行凭据，服务化后引入续租与过期 |
| `ModelRequest` | 消息、允许的工具 Schema、输出上限、模型配置和请求超时 |
| `ModelResponse` | `action` 为 `ToolCall` 或 `FinalAnswer`，附供应商模型标识、用量和结束原因。用量含输入与输出，可标记未知 |
| `ToolCall` | 工具名、结构化参数、可选供应商调用标识。Runtime 按任务及目标步骤分配稳定调用 ID |
| `Observation` | 成功或分类错误、有限长度的结果、是否截断、耗时、可选工作区引用 |
| `FinalAnswer` | 应用定义的结构化输出与摘要。应用策略验证结果的 Schema |
| `RunEvent` | `task_id`、`seq`、`step`、`epoch`、可选 `call_id`、事件类型、时间和脱敏字段 |

`step` 为已提交的步骤号，起始快照为 0。一次完成的工具观察或最终答案推进一步。模型重试、租约变化和工具调用意图各自写事件，保持 `step` 不变。步骤号与模型轮次数分别计数，以保留崩溃重试的真实开销。

## 2. 执行、策略与模型

| 模块与操作 | 输入、结果和约束 |
| --- | --- |
| `AgentEngine.Run(ctx, lease) → RunOutcome` | 加载任务、检查运行权和预算、处理未决操作、逐步推进。返回已提交的终态或控制权移交原因。丢失租约由外层 Worker 处理清理 |
| `AgentPolicy.BuildContext(state, budget) → ModelRequest` | 选择提示词、历史、工具和片段。引擎负责核对允许的工具和预算。耗时搜索经工具接口完成 |
| `AgentPolicy.ValidateFinal(answer) → FinalAnswer` | 按应用 Schema 验证输出。Phase 1 的 Coding Agent 返回相对路径、行号区间与定位依据 |
| `ModelProvider.Generate(ctx, request) → ModelResponse` | 统一响应、错误与用量。Go Mock 与 Python gRPC 客户端实现同一接口。每次请求只接受一个最终答案或一个工具调用 |
| `Clock.Now()` / `Clock.Wait(ctx, delay)` | 提供进程内计时与可取消等待。可控时钟用于测试退避与截止时间。租约使用数据库时钟 |

**上下文窗口。** 应用策略选择和裁剪历史，优先保留任务约束与最近失败信息。Go 按配置估算请求中的消息、工具 Schema 和协议开销，要求估算输入加输出上限同时符合模型上下文窗口和任务剩余 Token 预算。先截断较旧的可裁剪内容、限制工具输出并重新估算。必保留内容仍超窗时返回 `ContextWindowExceeded`，任务额度不足时返回 `BudgetExhausted`，两个场景均不派发模型请求。窗口是单次请求限制，Token 预算按整个任务累计。

**模型重试。** 新一轮在首次物理请求前扣减轮次，同一轮的重试只增加尝试次数。Phase 1 用内存计数，Phase 3 在请求前持久化计数与预留。传输超时和 429 可按剩余额度进行有限退避。鉴权错误、畸形响应和多工具响应在首版终止该任务。无响应时记录用量未知，按 [账本规则](database-design.md#4-预算与模型尝试)保守扣减。工具观察属于当前轮，已批准的工具在该轮剩余时限内可完成。进入下一轮前重新检查全部额度。

**时间与取消。** Worker 为任务和单次调用分别派生 Go context。Phase 3 在首次领取时建立持久截止时间，恢复时用数据库返回的剩余时长重建本地计时。本次 RPC 的截止时间取单次限制和任务剩余时长中的较小值。Python handler 读取剩余时长并应用于供应商请求，取消后结束可中断的工作。RPC 取消无法确认外部副作用是否发生。任务状态以 Go 侧原子提交为准，测试进程由 Go 沙箱适配器终止。 [Go context](https://pkg.go.dev/context) · [gRPC 截止时间](https://grpc.io/docs/guides/deadlines/)

## 3. 工具与工作区

| 模块与操作 | 契约 |
| --- | --- |
| `ToolRegistry.Register(definition, handler)` | Go 入口启动时注册。声明名称、参数 Schema、输出限制、执行时限、允许的应用和重放类别。名称重复则配置失败 |
| `ToolExecutor.Validate(call, scope) → ValidatedCall` | 先做注册查找、参数校验、授权和路径范围判定。未知工具和可修正参数错误形成观察，越权形成不可恢复错误 |
| `ToolExecutor.Execute(ctx, call, scope) → Observation` | 只接受已校验且已记意图的调用。按注册表派发至本地 Go handler 或 Python AdapterService |
| `Sandbox.Open(ctx, workspaceRef) → Workspace` | 返回当前代次的独立工作区和可重复调用的清理操作。Phase 2 起由 Go 侧 Docker 适配器运行预设测试入口 |

重放类别包括固定输入只读、任务工作区修改、支持外部幂等键、外部结果不可核对。工具声明和适配器地址由 Go 启动配置提供，模型只能选择工具与填写参数。Phase 1 的 Coding 演示使用 `search_code` 和 `read_file`，Python Echo 演示验证远程工具派发。工作区读写及测试在 Phase 2 由 Go 工具管理。

## 4. 存储与调度

| 操作 | 原子边界与调用方 |
| --- | --- |
| `TaskStore.Submit(ctx, spec, requestKey) → Task` | CLI 或 API 创建 Pending 和 step 0。相同提交键与内容返回原任务，冲突返回专用错误 |
| `RunStore.Load(ctx, lease) → RunState` | 返回同一视图下的任务、已提交快照、预算账本和未决意图。失效凭据报错 |
| `RunStore.ReserveModelAttempt(ctx, lease, expectedStep, reservation) → AttemptRef` | 检查租约、取消、步号与额度，预留预算并记尝试 |
| `RunStore.RecordToolIntent(ctx, lease, expectedStep, call, usage) → IntentRef` | 原子结算模型尝试并保存工具意图。重试同一持久化操作时核对请求标识及内容 |
| `RunStore.AuthorizeDispatch(ctx, lease, intentRef)` | 在每次实际派发前复核该意图尚未提交、执行权仍有效、未接受取消且未到截止时间，原子记录本次派发。提交与外部调用之间仍可能发生取消或租约过期 |
| `RunStore.RecordModelFailure(ctx, lease, attemptRef, failure)` | 结算失败的尝试，保留错误、已知用量或保守预留。轮内重试由引擎决定 |
| `RunStore.CommitStep(ctx, lease, expectedStep, commit)` | 原子保存观察或最终结果、快照、用量结算、进度与事件。最终步骤一并写成功终态。租约失效、取消或错步时拒绝 |
| `RunStore.Finish(ctx, lease, outcome)` | 应用状态规则处理无步骤推进的停止，包括失败、取消、调度重试和待核对。更新状态与事件 |
| `Scheduler.Claim(ctx, workerID) → Lease 或空` | 领取可运行任务。Phase 3 处理到期时间、代次及尝试次数。单进程由 CLI 驱动本地激活 |
| `Scheduler.Renew(ctx, lease) → Lease` | 只续当前且有效的租约。取消已登记时返回取消信号，执行者进入清理 |
| `Scheduler.ReapExpired(ctx, limit) → ReapSummary` | 批量复核到期运行并按状态机处理。废弃资源交由回收器清理 |
| `TaskStore.RequestCancel(ctx, taskID) → Task` | 原子记录取消请求或落已取消终态，重复请求返回当前状态 |

I/O 操作通过 Go context 传播取消与截止时间。内存版本先实现 CLI 所需操作。Phase 3 补齐续租、回收、事务和人工处置的存储契约。数据库连接故障导致提交结果未知时，Worker 暂停，重新读取后按操作标识与状态判定，外部工具的再次派发交给恢复逻辑。

## 5. 错误与事件

| 分类 | 处理 |
| --- | --- |
| `UnknownTool`、`InvalidToolArgs`、Phase 1 只读 `ToolTimeout` | 转可纠正观察并提交步骤，下一轮受剩余预算约束 |
| `ProviderRateLimited`、`ProviderTransient` | 轮内重试，耗尽后 `Failed`。Phase 3 的任务级重试独立处理可恢复执行故障 |
| `ProviderAuth`、`InvalidModelResponse`、`ToolForbidden`、`BudgetExhausted`、`ContextWindowExceeded` | 终止，保留稳定错误码和脱敏摘要 |
| `LeaseLost`、`StepConflict` | 停止当前执行者，重新读取权威状态。旧执行者不提交失败终态 |
| `CancelRequested` | 停止派发，尝试收尾后按状态机确认取消 |
| `ToolOutcomeUnknown` | 按重放类别处理，无法安全自动核对的调用进入 `NeedsReview` |

事件记录可观察的状态变更，重点覆盖模型尝试、工具意图、步骤提交、停止、重试、接管和资源清理。默认输出稳定字段与脱敏错误，文件内容、完整参数和凭证留在受控执行路径内。Phase 1 的 JSONL 便于复现实验，后续可用数据库 `seq` 去重并续读。

工具事件携带稳定 `call_id`，模型事件使用模型尝试编号关联。调用结束事件记录耗时、已知或未知的用量及错误类别，任务结束事件记录停止原因。Phase 3 保留领取、接管和首次新步骤提交的时间，供 Phase 4 计算排队与恢复耗时。

## 6. gRPC 与 Python SDK

| 服务 | 调用方向 | 方法与交付阶段 |
| --- | --- | --- |
| `AdapterService` | Go Worker/CLI → Python SDK 进程 | Phase 1 实现 `Generate` 与 `ExecuteTool` 两个 unary RPC |
| `TaskService` | gRPC 客户端 → Go 任务服务 | Phase 3 实现 `SubmitTask`、`GetTask`、`ListSteps`、`CancelTask`。与 HTTP 共享校验、幂等处理和权限边界 |

- 将 Protobuf 契约放在 `api/` 下并使用 `v1` 包。Go 与 Python 使用同一份定义生成 stub。Go 传输层将 Protobuf 消息映射为领域对象。兼容扩展保留现有字段号，删除字段时保留其编号。
- `Generate` 接收任务关联标识、目标步、模型尝试编号、消息、工具 Schema 和输出上限。返回动作的 `oneof`、用量，或结构化供应商错误。供应商 429 用应用错误标识，和 gRPC 传输错误区分。模型凭证由 Python 适配器从本地配置加载。
- `ExecuteTool` 接收稳定的 `call_id`、任务与当前代次、工具名、受限参数和结果大小限制。返回有限观察或分类错误。示例只运行 Echo 或固定样例只读 handler。Go 在派发前持久化意图，支持幂等键的 handler 在收到相同 `call_id` 时按原键处理。取消、超时或断线后，Go 以工具类别和持久记录决定能否重放。
- SDK 对外提供注册模型函数、注册工具 handler 和启动 gRPC 服务的薄包装。禁用会自动重放业务调用的客户端重试和供应商重试，由 Go 做显式重试判断。演示使用本地回环地址，适配器与 Runtime 相互信任。跨主机部署需配置凭证、授权和传输加密。
- gRPC 传输版本与 Checkpoint schema_version 分开演进。区分应用失败、传输失败和响应校验失败。Python 进程可以重启，恢复依据始终来自 Go 存储。 [gRPC Go 基础文档](https://grpc.io/docs/languages/go/basics/)
