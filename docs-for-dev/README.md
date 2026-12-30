# DeepTutor 开发者与智能体手册

从这里开始了解如何安装、排查或修改 DeepTutor。本手册适用于 **1.7.0 源码树**；
如果使用其他版本，请查阅与该版本标签对应的文档。版本号以
[`deeptutor/__version__.py`](../deeptutor/__version__.py) 为准。
除非页面另有说明，下文中的命令均在仓库根目录运行。

## 按任务选择阅读顺序

| 你的任务 | 阅读顺序 | 完成标准 |
| --- | --- | --- |
| 安装并配置应用 | [智能体设置](AGENT_SETUP.md) → [数据存储](DATA_STORAGE.md) | 依赖已就绪、模块可用、模型实际返回响应、应用可访问 |
| 修复现有安装 | [设置故障排查](AGENT_SETUP.md#6-troubleshooting) → 下方对应主题 | 原先失败的操作在同一实例、同一工作区中恢复正常 |
| 开发改动 | [开发](DEVELOPMENT.md) → [架构](ARCHITECTURE.md) → [测试](TESTING.md) | 通过针对性回归测试和适用的项目检查 |
| 新增或补全界面语言 | [语言](I18N.md) → [测试](TESTING.md) | 核对翻译目录的键是否一致，并通过类型检查、语言环境测试及相关功能的测试 |
| 添加工具或能力 | [工具与能力契约](TOOLS_AND_CAPABILITIES.md) → [模块](MODULES.md) | 通过注册、可用性、执行及最终结果测试 |
| 开发第三方扩展 | [插件](PLUGINS.md) → [可运行的 Learning Echo 示例](examples/learning_echo/README.md) | 通过 Wheel 包、清单、审批、工作进程及前端检查 |
| 排查流式传输或记忆问题 | [事件与进度](EVENTS_AND_PROGRESS.md) → [运行时设计](RUNTIME_DESIGN.md) | 验证持久化、重放和取消行为 |
| 部署或升级 | [模块](MODULES.md) → [容器化](CONTAINERIZATION.md) → [数据存储](DATA_STORAGE.md) | 确认版本匹配、数据保留、服务就绪，并验证一个有代表性的交互轮次 |

如果你是能使用终端的智能体，请在编辑前阅读本索引、[AGENTS.md](../AGENTS.md)
以及与当前任务相关的指南。[SKILL.md](../SKILL.md) 是精简的 CLI 参考。
照着示例操作前，先检查当前检出的代码、工作树改动、Python 环境和运行时主目录。
将现有用户数据和凭据与一次性测试数据分开。安装出现故障时，先排查原因，再决定是否重装。

## 主题索引

### 运行时与扩展开发

- [CodeBuddy 模型可用性](codebuddy-model-probe.md)

- [架构与源码职责](ARCHITECTURE.md)：入口、可持久化的交互轮次、前端边界和配置。
- [工具与能力](TOOLS_AND_CAPABILITIES.md)：单次调用的工具、接管整个轮次的流水线、
  上下文启用条件和统一的结果封装。
- [模块](MODULES.md)：发行包职责、安装和生命周期。
- [插件](PLUGINS.md)：清单、审核、工作进程、HTTP 和静态页面。
- [阅读扩展](READING_EXTENSIONS.md)：经验证的选区上下文和有界结果。
- [事件与进度](EVENTS_AND_PROGRESS.md)：区分轮次重放、索引进度和进程内通知。
- [运行时设计](RUNTIME_DESIGN.md)：惰性加载、隔离解析、私有模型历史及提示词缓存可观测性。
- [Claude 模型同步](CLAUDE_MODEL_SYNC.md)：通过 SDK 发现模型、模型目录和隔离的提供方会话。
- [语言](I18N.md)：界面语言与回复语言的区别、翻译目录规则，以及新增语言环境所需的全部接入点。
- [远程 Hermes 后端](remote-hermes-backend.md)：网关协议与已连接智能体集成。
- [知识与设置界面审计](perf/knowledge-settings-ui.md)：这些界面改动前后的实测数据、
  无障碍检查和载荷大小限制。
- [阅读与掌握度界面审计](perf/reading-mastery-ui.md)：改动前后的实测数据、
  布局稳定性、打包体积预算和无障碍检查。
- [聊天界面审计](perf/chat-ui.md)：聊天界面改动前后的实测数据、布局稳定性、
  打包体积预算和无障碍检查。

### 存储、部署和功能契约

- [数据存储](DATA_STORAGE.md)与[工作区](workspaces.md)：运行时主目录、账号及工作区范围、
  备份、资源分配和迁移。
- [服务端工作区选择器](SERVER_WORKSPACE_PICKER.md)：浏览服务端允许访问的目录并选择工作区根目录。
- [容器化](CONTAINERIZATION.md)与[请求筛查](SECURITY_GUARD.md)：部署配置、OAuth 回调端口和代理边界。
- [知识迁移](KNOWLEDGE_MIGRATION.md)、[索引恢复](INDEXING_RECOVERY.md)与[原文视觉素材](SOURCE_VISUALS.md)：
  数据导入、发布、原始证据和视觉评估。
- [科学研究](SCIENTIFIC_RESEARCH.md)：论文工具、证据和 MCP 授权。
- [练习](PRACTICE.md)：题目导入、复习记录和调度。
- [视频学习](watching-workspace.md)与[语音](VOICE_CONFIGURATION.md)：阅读功能的媒体迁移、
  字幕、语音适配器及验证。
- [回答质量排查](REASONING_SAFETY_CHECKLIST.md)：可复现的检索、引用、上下文和评估故障。

## 手册维护原则

每项契约只维护一个权威页面，其他地方链接到该页面。每个主题都应指向负责实现的代码或回归测试。
命令、路由、职责归属或存储方式变更时，更新受影响的示例；生成的模式定义和模块清单优先于文字说明。
注明每项检查能证明什么，并说明提供方、网络或平台方面的限制。

不要将任务计划、单次测试的用例数量、截图、私有路径、下载的参考仓库或不相关的产品调研写进手册。
将执行验证的证据放在 PR 中，或保存在本地被 Git 忽略的位置。在找到并验证相应的实现之前，
设计提案不能视为当前行为。
