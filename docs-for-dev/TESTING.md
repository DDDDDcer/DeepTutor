# 测试与验证

[手册](README.md) · [开发](DEVELOPMENT.md) · [模块](MODULES.md#validation)

使用仓库配置的工具和[智能体设置](AGENT_SETUP.md)中准备的环境。开发期间运行针对性检查，发布前通过改动所涉及的项目门禁。
仅修改文档时，无需执行付费模型调用或完整的渲染任务。

## 按改动类型选择检查

| 改动类型 | 最低验证要求 |
| --- | --- |
| 文档及 CLI 示例 | 核对链接和锚点、CLI 文档契约与命令帮助，确认没有过期路径 |
| Python 领域逻辑 | 用 pytest 定向复现；运行 Ruff；检查相关的导入边界 |
| API 或轮次事件 | 请求及授权测试、生成的契约检查、持久化和重放测试、消费端测试 |
| 前端行为 | 类型检查、针对性的 Node 或 Vitest 测试、依赖检查；涉及交互或布局时在浏览器中验证 |
| 模块职责或依赖 | 检查生成的依赖清单、模块隔离，并对 Wheel 包生命周期做冒烟测试 |
| 插件工作进程或打包页面 | 清单检查、运行时及生命周期测试、API 测试，以及参考示例的 Wheel 包验证 |
| 解析或子进程代码 | 用真实子进程验证成功、错误、超时和取消场景；运行适用的平台检查 |
| 提供方或模型集成 | 使用模拟对象的契约测试；必要时显式配置并探测真实提供方 |

## Python

```bash
python -m pytest tests/cli/test_docs_contract.py tests/scripts/test_docker_compose.py
python -m pytest tests/app tests/runtime/coordination
python -m pytest tests/plugins tests/api/test_plugins_router.py
python -m ruff check .
python -m ruff format --check .
lint-imports
python scripts/check_architecture.py
python scripts/sync_module_requirements.py --check
python scripts/check_repo_hygiene.py
```

`python scripts/check_architecture.py` 以已提交的 `scripts/architecture_baseline.json` 为基准，
检查分层依赖规则。新增违规会导致检查失败，已不存在的违规也必须从基准中删除（基准只允许缩减）。
修复一项已记录的违规后，运行：

```bash
python scripts/check_architecture.py --update-baseline
```

除非得到明确批准，否则不能扩大基准：

```bash
python scripts/check_architecture.py --update-baseline --allow-growth
```

在 PR 中，CI 还会将已提交的基准与目标分支的基准比较。新增任何违规条目或扩大包之间的循环依赖，
都会导致检查失败。维护者可通过 `architecture-baseline-growth` PR 标签批准有意扩大基准。

这些命令是不同的检查入口，请按改动选择相应测试套件，不要假定第一条命令覆盖所有改动。
完整的 Python 测试套件可用 `python -m pytest tests deeptutor/learning/tests` 运行。
部分集成用例需要 Redis、可选引擎或特定平台的可执行文件等测试环境。
请查阅跳过条件，并准确说明哪些检查未执行。

`check_repo_hygiene.py` 检查 Git 已跟踪的路径。更严格的 `check_workspace_hygiene.py` 还要求检出目录完全干净，
请在提交后运行，不要把预期中的改动误判为测试失败。

## Web 与生成的契约

在 `web/` 目录中运行：

```bash
npm run typecheck
npm run architecture:check
npm run test:node
npm run test:unit
npm run lint
npm run i18n:check
npm run contracts:check
```

`npm run check:fast` 运行上述确定性检查；`npm run check` 还会执行生产构建并检查各路由的体积预算。
修改后端模式定义后，运行 `npm run contracts:generate`，再检查并提交生成的差异。
生成器负责维护 [`web/contracts/`](../web/contracts/)，并调用 [Python 导出脚本](../scripts/export_frontend_contracts.py)。

需要渲染组件的测试使用 Vitest 和 Testing Library。Node 测试覆盖不依赖渲染的契约和状态逻辑。
Playwright 的 `npm run audit` 要求 `WEB_BASE_URL` 指向已运行的前端；关键场景和多工作进程测试项目各有自己的夹具要求，
详见 [`playwright.config.ts`](../web/playwright.config.ts)。不要让浏览器测试的写操作作用于学习者数据的唯一副本。

EPUB 测试项目使用真实 API。用一个全新、一次性的 `DEEPTUTOR_HOME` 启动后端和前端，关闭身份认证，
再将 `WEB_BASE_URL` 指向该前端。不需要配置模型，也不会调用提供方。测试会上传各不相同的合成 EPUB 文件，
创建阅读合集和会话，并在结束后清理自己创建的测试数据。
测试会在当前的阅读会话路由上验证原文锚点、章节导航、图片渲染和已保存 CFI 的恢复。

```bash
npx playwright install chromium webkit
WEB_BASE_URL=http://127.0.0.1:3000 npx playwright test \
  --project=epub-reader-chromium --project=epub-reader-webkit --workers=1
```

## 模块、引擎与可选集成

按照[模块 → 验证](MODULES.md#validation)中的说明，在一次性环境中验证 Wheel 包的安装、卸载、重装和数据保留。
不要用开发环境的 Python 解释器测试软件包卸载。

实验性的 TypeScript 引擎在 [`packages/chat-engine/`](../packages/chat-engine/) 下有自己的 `npm test`，
此外还有 Python 桥接与应用兼容性测试。权威测试矩阵见
[`tests.yml`](../.github/workflows/tests.yml) 和 [`modules.yml`](../.github/workflows/modules.yml)。

`deeptutor doctor --online` 会发起真实的模型请求。提示词缓存、视频渲染和多工作进程验收测试可能需要显式设置变量才能启用。
请说明实际的环境和所做的验证；历史测试数量和模拟提供方都无法证明当前生产环境中的行为。

## 审查文档改动

以每个文件所在的目录为起点检查相对链接，而不是以仓库根目录为起点。移动指南时，同时搜索 README 译文、
CLI 帮助、界面设置提示和测试夹具。链接到源码时不要依赖容易失效的行号。
用已安装 CLI 的 `--help` 和权威的清单或设置来核对命令及默认值。不要提交本地生成的产物或机密信息。
