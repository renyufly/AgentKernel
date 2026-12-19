# Phase 1 实施计划

**阶段目标**为完成一个可独立运行的 Go Agent Loop，并通过最小 Python SDK 验证模型与工具接入。正常演示使用 Go 内置脚本化模型搜索固定 Python 样例、读取命中片段并返回定位依据。跨语言演示用同一引擎调用 Python 模型 handler 和 Echo 工具。

Phase 1 使用内存存储。Phase 2 在工作区和 Docker 中验证修复闭环，Phase 3 交付 PostgreSQL Checkpoint、租约调度和 Go HTTP/gRPC 任务服务。 [开发总计划](plan.md) · [架构设计](architecture.md) · [模块与协议](module-interfaces.md) · [任务状态机](task-state-machine.md)

## 1. 环境与文件归属

Go 依赖用 `go.mod` 和 `go.sum` 管理，结构化日志用 `log/slog`。通过 `context.Context` 传播截止时间和取消，通过接口与可控时钟注入模型和工具 Mock。Protobuf 定义统一版本，明确记录 protoc 及 Go/Python 生成工具版本。Python SDK 使用 Python 3.12、grpcio 和 protobuf，示例的供应商调用只需一个 OpenAI 兼容 HTTP 适配器。用 `uv` 锁定 SDK 的依赖。

| 预计位置 | 职责 |
| --- | --- |
| `internal/runtime/task/`、`internal/runtime/store/` | Go 领域类型、状态转换、内存存储、步骤、意图和事件 |
| `internal/runtime/engine/`、`internal/runtime/llm/`、`internal/runtime/tools/` | Go Loop、预算、内置 Mock 与工具调度 |
| `internal/coding/` | Go 定位策略和只读仓库工具 |
| `cmd/agentkernel/` | Go CLI 装配与 JSONL 导出 |
| `api/adapter/v1/`、`internal/transport/` | Protobuf 契约、Go gRPC adapter client 和消息映射 |
| `sdk/python/` | Python SDK 的 gRPC 服务、handler 注册、模型与 Echo 示例、SDK 测试 |
| `tests/fixtures/` | 版本固定的样例、预录模型响应和错误用例 |

## 2. 按依赖实施

| 顺序 | 工作项 | 完成标志 |
| --- | --- | --- |
| 1 | 初始化 Go 模块。定义任务、快照、模型响应、工具观察和错误类型 | Go 领域类型独立于 Protobuf 生成代码，`go test ./...` 能发现测试 |
| 2 | 实现 Go 状态机和内存存储，保存初始快照、预期步号、调用意图、预算和事件 | 非法转换、重复或错步提交被拒绝，快照和事件不出现部分更新 |
| 3 | 实现 Go 脚本化模型、可控时钟、工具注册表和 Loop | Echo 交互可以完成。Go 校验上下文窗口、总 Token、轮次、请求次数、时限与取消，可复现 429 退避 |
| 4 | 实现 Go 只读定位工具与 Coding 策略，准备样例 Issue、期望路径和行号 | 纯 Go 演示依次搜索、读取、返回定位；样例文件内容保持一致 |
| 5 | 定义 `AdapterService` 的 `Generate` 与 `ExecuteTool`，生成双方 stub 并实现 Go 客户端 | Go Mock 和 gRPC adapter 可替换，响应包含结构化动作及用量，RPC 有明确的截止时间 |
| 6 | 编写 Python 薄 SDK，接入脚本化模型、Echo 与 OpenAI 兼容模型示例 | 手写 SDK 约 200–400 行，生成文件、测试与示例单列。配置本地 handler 即可运行，真实模型发送使用预录传输测试 |
| 7 | 完成双模式演示，覆盖传输故障并记录实测 | README 给出环境准备和命令，测试报告记录环境、通过数、未测项与阶段遗留事项 |

## 3. 本地演示契约

| 演示 | 计划命令与预期结果 |
| --- | --- |
| 纯 Go 定位 | `go run ./cmd/agentkernel demo --mock`，输出任务状态、定位结果、工具顺序和轨迹位置。依赖准备完成后可断网运行 |
| 预算停止 | `go run ./cmd/agentkernel demo --mock --max-rounds 1`，只执行首次搜索并提交观察，此后模型调用次数保持为 1，返回非零退出码及轮次耗尽原因 |
| 跨语言接入 | 在已安装 SDK 依赖的 Python 环境运行 `python sdk/python/examples/mock_adapter.py --listen 127.0.0.1:50071`。另一终端运行 `go run ./cmd/agentkernel demo --agent echo --adapter 127.0.0.1:50071`。由 Go 触发 Python 模型和 Echo handler，最终状态与事件仍由 Go 记录 |
| 自动化 | `go test ./...` 运行纯 Go 核心测试。Python SDK 运行 `python -m pytest sdk/python/tests`，跨语言集成测试在安装两边依赖后通过 `go test -tags=adapter_integration ./tests/adapter/...` 显式运行 |

演示初值保留 4 轮、6 次模型尝试、20 秒和 4096 Token。单次模型和工具时限分别为 5 秒和 2 秒。轮内退避测试使用 100 毫秒起步、1 秒封顶的可控时钟。核心测试无需 Python 进程、数据库、Docker 或模型密钥。跨语言测试使用回环和 Mock handler。

## 4. 测试与退出条件

| 验收项 | 断言 |
| --- | --- |
| 正常执行 | 从 step 0 开始，搜索、读取和最终答案各推进一步。输出命中路径、行区间及定位依据 |
| Runtime 可复用 | Go Echo 和 Coding 使用同一引擎与存储。依赖检查确认 `internal/runtime` 独立于 Coding Agent 和 SDK |
| 工具失败 | 未注册、参数错误和越权调用不会到达 handler。只读工具超时产生受限观察 |
| 模型失败 | 429 按可控时钟退避，达到模型尝试上限后停止。鉴权与畸形响应各归入对应错误，保留最后有效 step |
| 时间与 Token | 等待和退避计入总时限。预留检查失败时调用次数不增加。响应丢失记录未知用量 |
| 上下文窗口 | 构造含长历史和大工具输出的请求，断言裁剪后仍保留任务约束和最近失败信息。必保留内容仍超窗时返回 `ContextWindowExceeded`，模型调用次数不增加 |
| 取消与一致性 | 模型后或工具前收到取消时停止派发。用可控的同步点分别验证取消先登记、最终结果先提交两种顺序。错步或重复提交后快照、结果和事件均保持原视图 |
| RPC 边界 | 用预录响应验证动作、用量、供应商 429 与 gRPC 传输失败的映射。断开 Python 进程时 Go 在期限内结束调用，依规则重试或停止，轨迹仍可读 |
| 轨迹与配置 | JSONL 可解析，任务内序号递增。用任务 ID、步骤号和调用 ID 核对工具顺序，用模型尝试编号关联调用与用量，并检查耗时、错误与终止原因。公开轨迹通过脱敏校验。两次离线演示可核对同样的工具顺序和答案 |

阶段评审以实际命令结果为准。提交阶段成果时同步更新 README、架构及后续计划，附最小可公开轨迹和测试报告。本文件的命令与验收仍是实施目标。
