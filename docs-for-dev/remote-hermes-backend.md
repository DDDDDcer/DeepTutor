# 远程 Hermes Agent 后端

[开发手册](README.md) · [相关指南](ARCHITECTURE.md)

通过 DeepTutor 的「连接的智能体」功能可直接调用 Hermes Agent 网关，无需在 DeepTutor 容器中安装 Hermes CLI。后端类型为 `hermes_remote`，显示名称为 **Hermes Agent（远程）**（英文 **Hermes Agent (remote)**）。

## 配置

此后端的设置位于常规 `subagent.json` 设置文件的 `backends.hermes_remote` 下：

- `enabled`：是否允许聊天委派任务给此后端。
- `base_url`：网关根地址，例如 `http://hermes-uni:8642`。
- `api_key_env`：存放网关 Bearer 令牌的环境变量名。默认值为 `DEEPTUTOR_HERMES_REMOTE_API_KEY`。
- `profile`：仅供参考的部署／配置档名称；它不是凭据，也不用于拼接 URL。
- `model`、`effort`、`system_prompt`、`auto_approve`：与本地后端共用的运行控制选项。
- `idle_timeout_seconds`：相邻 SSE 帧之间允许的最长空闲时间（默认为 `600`）。网关的保活消息会重置空闲计时器。

API 密钥只能通过环境变量提供。不接受在设置中内联填写密钥，也不会持久化密钥或通过 `GET /api/subagents/settings` 返回密钥。
网关 URL 必须使用 HTTP(S)，且不能包含凭据、查询字符串或片段。可选的 `/p/<profile>` 前缀支持 Hermes 多配置档路由。
不会跟随任何重定向。

## HTTP 接口约定

适配器通过 Bearer 令牌（`Authorization: Bearer ...`）验证请求身份，并显式设置连接、读取、写入和连接池超时。各端点和机器可读的功能约定见 [Hermes API 服务器指南](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server/)。

1. `GET /v1/capabilities` 检测后端是否可用，并验证所配置的网关是否声明支持提交运行任务、流式传输事件、停止任务、响应审批请求以及访问会话资源。检测会区分 `not_configured`、`key_missing`、`unreachable`、`unauthorized` 和 `incompatible`。
2. `POST /v1/runs` 启动一次运行。请求使用 `input` 传递用户提示，使用 `instructions` 传递新会话的可选系统指令；已配置模型或推理强度时分别发送 `model` 和 `model_options.reasoning_effort`；恢复会话时发送 `session_id`。服务器返回 HTTP 202 及 `{ "run_id": "...", "status": "started" }`。全新运行使用自己的运行 ID 作为会话 ID；恢复运行则沿用传入的会话 ID。
   恢复运行之前，适配器会请求 `GET /api/sessions/{session_id}/messages`。它只保留非空的用户和助手消息，排除工具记录，并以 `conversation_history` 发送最近至多 40 条消息。如果返回 404，说明会话已不存在：适配器会丢弃旧会话 ID 和相关请求头，不携带历史记录重新启动，并再次应用 `system_prompt`。
3. `GET /v1/runs/{run_id}/events` 是一个 SSE 流。每帧中的 JSON 位于 `data:` 行。适配器处理以下事件对象：
   `message.delta`（`delta`）、`tool.started`（`tool`、`preview`）、`tool.completed`（`tool`、`error`）、`reasoning.available`（`text`）、`approval.request`、`run.completed`（`output`）、`run.failed`（`error`）和 `run.cancelled`。工具生命周期事件转换为工具调用／工具结果记录；回答增量按合并 ID `hermes_remote:final` 累积成文本；其他生命周期事件转换为日志／错误记录。网关通过同一个流发送工具／推理、文本／完成和审批事件。
4. `POST /v1/runs/{run_id}/approval` 处理待审批请求。自动审批时，请求体为 `{ "choice": "once" }`；`auto_approve` 为 false 时，请求体为 `{ "choice": "deny" }`。如果提交审批决定失败，适配器会报告错误并停止运行，而不是无限等待。
5. `POST /v1/runs/{run_id}/stop` 中断运行。收到取消信号时，适配器会在一个不受取消影响且有时限的清理窗口内发送此请求，随后重新抛出取消异常；SSE 空闲超时也会发送此请求，并返回错误。

为延续会话，适配器同时使用网关文档中规定的 `X-Hermes-Session-Id` 请求头和 `session_id` 请求字段，还会为兼容性发送 `X-Hermes-Session` 请求头。新建会话或查询历史记录发现会话已不存在（404）时，会发送自定义 `system_prompt`。每个请求都会携带固定的 `CONSULT_ORIGIN_INSTRUCTION` 指令来防止递归委派：它会标明请求来自 DeepTutor 的连接智能体，并要求网关智能体直接作答，不要将任务委派回 DeepTutor。

`/v1/runs` API 没有图片上传字段，因此不会向远程网关发送附件或附件在 DeepTutor 中的本地路径。

## 隔离与安全

此后端让 Hermes 网关独立于 DeepTutor 的进程或容器：工具在网关主机上运行，而不是在 DeepTutor 中运行。每个 DeepTutor 聊天只使用为其返回的会话 ID；不要在不同用户或聊天之间共用会话 ID。
不要将 `API_SERVER_KEY`（网关服务端密钥）或 `DEEPTUTOR_HERMES_REMOTE_API_KEY`（DeepTutor 侧该环境变量的值）写入设置文件、日志、事件文本或前端载荷。

除适配器公开的结构化 SSE 生命周期事件外，流式传输不会产生额外输出。适配器不会轮询或重试 `POST /v1/runs`；调用方取消或触发空闲超时时，适配器始终会在限定时间内尝试停止运行。

## 实现与验证

- [deeptutor/services/subagent/hermes_remote.py](../deeptutor/services/subagent/hermes_remote.py)
- [deeptutor/services/subagent/hermes_remote_client.py](../deeptutor/services/subagent/hermes_remote_client.py)
- [deeptutor/services/subagent/hermes_remote_events.py](../deeptutor/services/subagent/hermes_remote_events.py)
- [tests/services/test_hermes_remote_backend.py](../tests/services/test_hermes_remote_backend.py)
