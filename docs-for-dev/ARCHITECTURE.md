# 架构与源码职责

[开发手册](README.md) · [开发指南](DEVELOPMENT.md) · [事件](EVENTS_AND_PROGRESS.md)

DeepTutor 1.7.0 使用同一个源码仓库，各 Python 模块独立打包。CLI、WebSocket 和 Python SDK 的入口统一经过负责持久化的应用服务，再执行相应能力。

```mermaid
flowchart TD
  CLI[Typer CLI] --> APP[TurnApplicationService]
  WS[WebSocket adapter] --> APP
  SDK[DeepTutorApp SDK] --> APP
  APP <--> STORE[Session store and runtime coordinator]
  APP --> ENGINE[TurnEngine]
  ENGINE --> ORCH[ChatOrchestrator]
  ORCH --> CAP[Selected capability]
  CAP --> LOOP[Agent loop or stage pipeline]
  LOOP --> TOOLS[Authorized tool registry]
  CAP --> BUS[Per-turn StreamBus]
  BUS --> STORE
  STORE --> REPLAY[Adapter replay to consumers]
```

## 跟踪请求

| 职责 | 对应源码 |
| --- | --- |
| CLI 解析与命令 | [`deeptutor_cli/main.py`](../deeptutor_cli/main.py) |
| SDK 门面与应用请求 | [`deeptutor/app/`](../deeptutor/app/) |
| 请求受理、执行与重放（含持久化） | [`app/service.py`](../deeptutor/app/service.py) |
| WebSocket 适配 | [`unified_ws.py`](../deeptutor/api/routers/unified_ws.py) |
| 底层执行 | [`runtime/turn_engine.py`](../deeptutor/runtime/turn_engine.py) |
| 根据上下文路由到相应能力 | [`runtime/orchestrator.py`](../deeptutor/runtime/orchestrator.py) |
| 能力与工具注册 | [`runtime/registry/`](../deeptutor/runtime/registry/) |
| 各模块提供的组件 | [`modules/manifests/`](../deeptutor/modules/manifests/) |
| 共享对话循环 | [`agents/loop/`](../deeptutor/agents/loop/) |
| 持久化会话与轮次生命周期 | [`services/session/`](../deeptutor/services/session/) |
| 工作进程租约与通知 | [`runtime/coordination/`](../deeptutor/runtime/coordination/) |

[`core/context.py`](../deeptutor/core/context.py) 中的 `UnifiedContext` 是执行上下文。各入口应使用应用服务，不应直接实例化编排器而绕过持久化状态。持久化、提交标识、重放、取消和恢复均由共享的应用服务与运行时链路负责。修改流式传输行为前，请先阅读[事件](EVENTS_AND_PROGRESS.md)。

## 工具、能力与模块

工具是由模型选择的一项操作。能力负责完整的一轮交互，可以运行共享循环，也可以运行多阶段流程。默认能力是 `chat`；其他工具是否可用，取决于激活的能力和上下文。所有能力都按统一格式返回结果，其中包含用量成本。参见[扩展契约](TOOLS_AND_CAPABILITIES.md)。

官方[模块清单](MODULES.md#ownership-and-assembly)定义包路径、依赖项、能力、路由、CLI 命令组、导航和生命周期回调。已安装、已启用和已就绪是三种不同的状态。读取元数据时不得依赖导入不可用的功能包。第三方[插件](PLUGINS.md)另有审核与生命周期规则，不同于官方模块的 wheel 包。

## 配置与隔离

[`runtime/home.py`](../deeptutor/runtime/home.py) 解析运行时主目录；[`services/config/runtime_settings.py`](../deeptutor/services/config/runtime_settings.py) 管理设置及支持的进程级配置覆盖。运行时设置存放在 `data/user/settings/` 下；应用不从 `.env` 读取配置。容器启动时有自己的 JSON 转环境变量机制，见[容器化](CONTAINERIZATION.md#runtime-configuration)。

账号授权和工作区选择需分别检查。路径和服务通过 [`services/workspace/`](../deeptutor/services/workspace/) 和 [`services/path_service.py`](../deeptutor/services/path_service.py) 解析。所选工作区的数据、账号凭据和共享资源授权各有不同的生命周期；修改迁移逻辑或缓存之前，请查阅[本地数据存储](DATA_STORAGE.md)和[工作区契约](workspaces.md)。

## 前端边界

[`web/app/`](../web/app/) 中的 Next.js App Router 负责组装页面。[`web/features/`](../web/features/) 按功能划分领域逻辑、状态存储和传输代码。[`web/shared/`](../web/shared/) 提供可复用的 UI 和传输基础组件。[`web/contracts/`](../web/contracts/) 存放生成的 API 和轮次契约。

[依赖规则](../web/.dependency-cruiser.cjs)禁止循环依赖、导入路由的 `page.tsx` 模块、共享代码向上依赖，以及功能模块的领域、状态存储或传输代码导入渲染层（规则明确列出的设置状态存储除外）。优先复用现有的传输层和状态存储，不要在组件内部另行实现 WebSocket、重试或持久化。

[`web/proxy.ts`](../web/proxy.ts) 将 API 和 WebSocket 流量转发到后端。浏览器侧设置和服务器运行时配置分属不同边界；不要将部署地址或机密信息硬编码到客户端。

## 实验性引擎路径

Python 调度器仍是默认选项。可通过 `DEEPTUTOR_CHAT_ENGINE` 选择实验性的 TypeScript 执行路径，实现位于 [`packages/chat-engine/`](../packages/chat-engine/) 和 [`runtime/ts_engine/`](../deeptutor/runtime/ts_engine/)。原生执行路径有兼容性检查和 Python 集成点。旧迁移计划并不意味着整个后端已经迁移到 TypeScript。修改这部分代码时，必须保留应用服务、存储和公开事件的契约；参见[测试](TESTING.md)中的专用引擎任务。
