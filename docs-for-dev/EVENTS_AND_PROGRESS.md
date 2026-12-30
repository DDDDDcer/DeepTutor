# 事件、持久化重放与索引进度

[开发手册](README.md) · [架构](ARCHITECTURE.md) · [索引恢复](INDEXING_RECOVERY.md)

不同事件系统提供不同的持久化保证。排查时先确定涉及哪项操作；仅在进程内传递的通知不是持久化的轮次日志。

| 流程 | 主要负责模块 | 检查项 |
| --- | --- | --- |
| 模型交互轮次 | [应用服务](../deeptutor/app/service.py)、[轮次运行时](../deeptutor/services/session/turn_runtime.py)、[StreamBus](../deeptutor/runtime/stream_bus.py) | 提交标识、已持久化的事件序号、重放游标、终态事件 |
| 多工作进程协调 | [协调器](../deeptutor/runtime/coordination/) | 租约持有者、隔离过期持有者的机制（fencing）、取消通知、恢复 |
| 知识库资料导入 | [进度跟踪器](../deeptutor/knowledge/progress_tracker.py)、[索引日志](../deeptutor/knowledge/indexing_run.py) | 任务标识、各来源的处理结果、发布状态、最近活动 |
| 知识库界面传输 | [进度端口](../deeptutor/knowledge/progress_events.py)、[广播器](../deeptutor/api/utils/progress_broadcaster.py)、[任务流](../deeptutor/api/utils/task_log_stream.py) | 快照、WebSocket 进度、SSE 日志与终态 |
| 进程内通知 | [EventBus](../deeptutor/events/event_bus.py) | 当前发布方和订阅方、进程生命周期 |

## 轮次生命周期

应用服务通过共享的会话存储和运行时协调轮次的受理与执行。每轮执行都有独立的流式事件总线；事件必须先进入持久化与重放链路，再由适配器交付给消费者。仅凭浏览器断开连接，不能认定该轮次已经失败，也不能再次执行。恢复时必须区分租约仍有效和工作进程已丢失的情况，并保留终态。

修改流式传输时，应测试重复提交、收到部分输出后重连、终态事件之后的重放、取消以及工作进程丢失。保留事件 ID、序号及现有投影规则，不要把到达顺序或渲染后的文本当作持久化的事实来源。协议类型位于 [`core/stream.py`](../deeptutor/core/stream.py)；前端使用 [`web/contracts/`](../web/contracts/) 下的契约。

单个工作进程可以使用内存协调器。多个后端工作进程必须使用 Redis 协调，通过 `system.backend_workers` 和 `integrations.turn_coordination` 配置。[设置校验器](../deeptutor/runtime/coordination/settings.py)会拒绝在配置多个工作进程时使用内存协调器，也会拒绝未提供 URL 的 Redis 配置。Redis 负责协调与通知，不替代会话存储。`deeptutor doctor runtime --format json` 可输出运行时诊断信息。

## 知识库进度

`ProgressTracker` 持久化快照，并通过注入的进度端口发送事件。API 层接入 WebSocket 和 SSE 端口；领域代码不得为了报告进度而导入 FastAPI。即使没有面向浏览器的广播器，CLI 和 SDK 执行时仍可持久化进度。

知识库路由提供用于报告进度的 WebSocket 和用于传输任务日志的 SSE 流。[`useKnowledgeProgress`](../web/hooks/useKnowledgeProgress.ts) 合并两路信息，跟踪预期任务，并核对和更新终态。重连或应用快照时，必须保留工作区范围和任务标识。日志和估算的进度百分比仅供观察，不能证明索引已经发布。

[索引日志](INDEXING_RECOVERY.md)按来源记录成功、失败和中断的工作。完成状态必须与持久化的发布状态一致；解析器处理到最后一批并不等于索引已发布。重建时不得用不完整的候选版本替换可查询版本。有关解析检查点和精确的来源定位信息，另请参阅[来源可视化](SOURCE_VISUALS.md)。

## 排查顺序

1. 确认账号、工作区、会话与轮次 ID 或知识库与任务 ID，以及相关时间范围。
2. 先检查持久化状态，再检查协调器、工作进程和传输链路。
3. 将浏览器的游标或任务标识与服务器的持久化状态进行比对。
4. 使用测试夹具复现断线、旧快照和重复帧。不要手动覆盖成功状态字段来修复进度。
5. 重新打开页面后再确认终态，不要只在原浏览器连接仍保持时验证。

相关测试包括[应用服务测试](../tests/app/)、[协调测试](../tests/runtime/coordination/)、[知识库测试](../tests/knowledge/)和[知识库进度 WebSocket 测试](../tests/api/test_knowledge_progress_ws.py)。
