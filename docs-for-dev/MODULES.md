# 模块与安装

[开发手册](README.md) · [相关指南](TESTING.md)

DeepTutor 使用一个源码仓库，拆分为多个文件互不重叠的 Python 分发包。`deeptutor` 提供共享的轮次运行时、CLI 和 Python SDK。功能分发包将代码添加到同一个包命名空间，但不会覆盖核心文件。`deeptutor-cli` 是兼容性元包：它依赖核心包，自身不包含 Python 文件或控制台脚本。`deeptutor[full]` 是一套安装配置，而不是会阻止卸载单个应用的常驻元包。

自 1.7.0 起采用模块化分发方案；每次发布都必须一并发布整套分发包。1.6.15 及更早版本采用旧布局，没有这些模块边界。也支持在本地构建 wheel。

<a name="source-checkout"></a>

## 从源码检出目录安装

```sh
python -m pip install -r requirements/full.txt
python -m pip install -e . --no-deps
(cd web && npm ci)
deeptutor module list
deeptutor module disable solve
deeptutor module enable solve
```

源码检出目录中包含所有源码模块。`enable` 和 `disable` 遵循与 wheel 安装相同的装配规则。`install` 和 `uninstall` 刻意限定在 wheel 安装环境中运行，以免删除受版本控制的源码文件。源码依赖清单由 `python scripts/sync_module_requirements.py` 生成。在 CI 中使用 `--check` 检测清单是否与声明一致。`requirements/core.txt` 和 `server.txt` 是最小依赖清单；`full.txt` 提供源码和 Docker 常规完整运行所需的依赖。系统根据项目文件和模块构建脚本识别源码归档和 Docker 镜像，不要求存在 `.git`。可使用 `python scripts/install_extras.py <extra>` 添加可选的源码依赖；此命令会解析模块依赖，不会在源码树上重复安装功能 wheel。

## 可选的文档解析器

若要使用 Docling、LiteParse、MarkItDown 或 PyMuPDF4LLM，请将下方的 `<engine>` 分别替换为 `docling`、`liteparse`、`markitdown` 或 `pymupdf4llm`。文档解析（Document Parsing）设置页不会向正在运行的服务端环境安装包。

- **Docker：** 在现有部署的环境配置中，将 `parse-<engine>` 添加到 `DEEPTUTOR_EXTRAS`，保留已声明的其他可选依赖项。沿用原有配置与挂载重新创建同一个服务（若使用 Compose，请沿用同一个项目和相同的 Compose 文件执行 `docker compose up -d`）。入口脚本会在每次启动时重新应用这些可选依赖配置。安装失败不会阻止启动；重新检查可用性前，请先查看服务启动日志。数据挂载会保留用户数据，而不会保留容器中的 Python 包。
- **源码：** 停止 DeepTutor，然后在源码检出目录中，使用服务端的 Python 环境运行 `python scripts/install_extras.py parse-<engine>`。随后重启同一个实例。
- **Wheel：** 停止 DeepTutor，然后在服务端的 Python 环境中运行 `deeptutor module install parser-<engine>`。使用相同的运行时主目录重启。不要对源码树使用此命令。

返回文档解析设置页，选择**重新检查可用性**（Recheck availability）。此操作仅刷新解析引擎的可用状态，不会安装包。即使未安装本地包，Docling 的远程服务端模式仍然可用。本地包可用后，模型下载仍需单独触发。

## 独立安装 wheel

```sh
python scripts/build_modules.py --output dist/modules
python -m venv /tmp/deeptutor-modules
/tmp/deeptutor-modules/bin/python -m pip install --find-links dist/modules deeptutor
/tmp/deeptutor-modules/bin/deeptutor module install solve --wheelhouse dist/modules
/tmp/deeptutor-modules/bin/deeptutor module install renderer-manim --wheelhouse dist/modules
/tmp/deeptutor-modules/bin/deeptutor module disable solve
/tmp/deeptutor-modules/bin/deeptutor module enable solve
/tmp/deeptutor-modules/bin/deeptutor module uninstall solve --dry-run
/tmp/deeptutor-modules/bin/deeptutor module uninstall solve
```

在 Windows 上，使用对应的 `Scripts/python.exe` 和 `Scripts/deeptutor.exe`。运行命令时请使用与应用相同的 `DEEPTUTOR_HOME`。Python 包按环境安装；模块启用状态保存在 `<home>/data/system/modules.json`，作用于整个部署，而不是单个学习者。`--wheelhouse` 可在包索引之外提供本地构建的 wheel。
安装或卸载模块要求 DeepTutor 所在的运行环境中有 pip。如果缺少 pip，请将 DeepTutor 打印的命令复制到它指定的 Shell 中。该命令使用 DeepTutor 所用 Python 的完整路径，因此无需切换当前 Shell 的环境。Windows 上请使用 PowerShell。

```powershell
& 'C:\DeepTutor env\Scripts\python.exe' -m ensurepip --upgrade
```

在 macOS 或 Linux 上，请在 Bash、Zsh 等 POSIX Shell 中运行以下命令。

```sh
'/path/to/DeepTutor env/bin/python' -m ensurepip --upgrade
```

如果 `ensurepip` 不可用但已安装 uv，请复制执行打印出的 `uv pip install --python … pip` 命令。它会使用同一个 Python 解释器。装好 pip 后，重试原来的 DeepTutor 命令。

先安装 API 所需的 `server`，再安装提供打包 Web 资源的 `web`。Web wheel 需要由 `scripts/prepare_web_package.py` 生成的资源，才能通过 `deeptutor start` 启动；从源码运行的开发服务器则使用检出目录中的 `web/`。构建和发布自动化流程会先准备 Web 资源，再构建整套 wheel。

<a name="upgrade-from-1615"></a>

## 从 1.6.15 升级

停止旧进程并备份其运行时主目录。先构建候选版本的 wheel，确保其中包含打包好的 Web 资源。在旧环境的一份可丢弃副本中，使用以下命令升级：
`python -m pip install --upgrade --find-links dist/modules
"deeptutor[full]==<candidate-version>"`。如果已安装旧版 `deeptutor-cli`，请先执行 `python -m pip uninstall deeptutor-cli`，然后运行升级命令，也可以一并安装新的兼容别名包。旧版 CLI 与新核心包包含相同的 Python 文件：pip 会先安装作为新版 CLI 依赖的核心包，再卸载旧版 CLI，从而删除刚安装的文件。先卸载旧版 CLI 可以避免这个冲突，并保留运行时主目录中的数据。若只迁移 CLI，请在卸载后安装 `deeptutor-cli==<candidate-version>`。务必指定准确的候选版本，以免解析出已发布的较早版本。保持 `DEEPTUTOR_HOME` 不变，运行 `pip check`，查看 `deeptutor module list`，并验证聊天、持久化会话及 Web 启动，再升级实际环境。不要用唯一的一份用户数据做测试。只升级核心包不会保留旧版完整应用的安装配置。

所有构建都以 `deeptutor/__version__.py` 为版本来源，包括从源码构建的 CLI 兼容包。可选依赖以模板形式定义在 `tool.deeptutor.optional-dependencies` 中；setuptools 和模块构建器都会按该版本锁定内部依赖。升级发布版本时，不得让依赖继续指向上一套模块版本。

<a name="ownership-and-assembly"></a>

## 归属与装配

`deeptutor/modules/manifests/*.json` 是权威目录。每份清单声明模块负责的路径、依赖要求、轮次能力、循环扩展、工具名称、API 路由器和授权策略、CLI 命令组、导航路径及后台服务回调。路径匹配以最长者为准。共享协议和轻量的上下文元数据保留在核心包中；功能实现留在各自的分发包中。构建器会拒绝文件重叠的 wheel。

| 模块组 | 内容 |
| --- | --- |
| core | 持久化轮次、聊天、提问、共享工具、CLI／SDK、设置和会话 |
| server / web | API 和身份验证适配器／打包的 Next.js 资源 |
| solve / questions / research | 规划循环／问题生成／研究流水线 |
| visualize / renderer-manim | HTML、SVG 和图表可视化组件／可选的 Manim 流水线 |
| video-lesson / audio-overview | 浏览器课程／音频概览生成 |
| knowledge / parsing | 检索和摄取／文档解析实现 |
| reading / mastery / books | 阅读和观看／引导式学习／书籍应用 |
| memory / notebook / co-writer / calendar | 可选的应用服务及其路由 |
| partners / providers | 伙伴运行时和渠道 SDK／可选的模型提供商 SDK |
| parser-* | 补充解析器依赖的分发包，依赖 parsing |

依赖关系有明确声明且无环。例如，`reading` 应用会使用 `knowledge`、`parsing`、`mastery` 和 `notebook` 的存储，因此当前依赖这些模块。书籍（Books）应用的标准章节块和基于指定来源生成内容的功能还需要 `questions`、`visualize` 和 `mastery`。可选集成另行列出：日历不需要掌握路径即可使用，研究和问题生成不需要知识库即可使用，文档解析从不导入知识库存储。选择当前不可用的集成时，会返回安装提示。知识前沿（Knowledge Frontier）同时需要研究和知识库功能；工具可以声明额外的依赖，而无需让所属应用的每一种用法都依赖这些模块。
只要还有已启用的模块依赖某个模块，就不能禁用该模块。只要仍有已安装的模块依赖它，即使依赖方已禁用，也不能卸载它。启用或安装模块时，会按顺序解析依赖。核心模块不可禁用或移除。

加载器不会导入未安装或已禁用的能力或循环实现。请求模式采用延迟加载。循环扩展每轮实例化一次，并在上下文变化时重新判断是否激活；实例不会跨轮次共享。仍会检查托管插件是否已被撤销授权。后台启动和停止回调仍保持配对，以便在部分组件启动后发生故障时回滚。模块提供的路由器保留现有 API 身份验证策略；模块状态不构成权限授予。

`GET /api/modules` 需要身份验证，并分别公开已安装、已启用和就绪状态。运行时（Runtime）设置页会显示这些状态和需要停机执行的命令。侧边栏与页面访问遵循导航归属；装配 API 路由时也会排除未安装模块的路由，包括共享路由器中专属于某功能模块的路径。就绪检查会检查包依赖、核心包与模块的版本是否一致，以及外部可执行文件。已配置的提供商凭据和服务连通性仍由现有的设置就绪检查系统负责。

## 生命周期保障

官方模块共用一个解释器。运行中的应用容器持有共享环境租约；更改模块需要跨进程获取独占租约。不同的 Python 环境共用同一主目录时，另一把租约会保护该部署的模块选择状态。更改包或模块选择之前，先停止 CLI 轮次和 API 工作进程。这种协作式锁无法阻止直接在外部运行的 `pip` 命令。

安装首先解析依赖，拒绝替换已有包的版本，并在修改环境之前构建解析出的确切产物。如果添加包后安装失败（包括保存模块选择失败），会移除新添加的分发包。格式有误的选择配置会在更改任何包之前被拒绝。只有包操作全部成功后，才会原子替换模块选择配置。遇到依赖冲突时，请使用新环境或显式升级现有环境。此流程不提供能跨机器崩溃保持原子性的文件系统事务；如果机器中断了操作，仍需按常规方式用 pip 修复或重装。

卸载只会移除选中的分发包。共享依赖会保留，因为其他应用可能仍在使用。用户设置、会话、笔记本、知识库、生成的产物和凭据都不会被清除。重装时会继续使用保留的数据。没有隐式删除数据的命令。

从正在运行的设置或初始化会话发起安装解析器包的请求，现在只会返回停机后执行的模块命令，不会再在有轮次运行时直接升级包。模型权重下载仍在后台运行，因为它不会修改 Python 代码。第三方托管插件继续使用现有的隔离环境。

## 第三方工作进程扩展

托管插件的工作进程使用各自的环境和生命周期，与官方模块 wheel 分开。参见[插件的流式传输与取消](PLUGINS.md#worker-protocol-and-cancellation)和[可运行示例](examples/learning_echo/README.md)。

<a name="validation"></a>

## 验证

```sh
python scripts/sync_module_requirements.py --check
python -m pytest tests/modules tests/test_packaging_metadata.py
python scripts/build_modules.py --output dist/modules
python scripts/check_module_install.py --wheelhouse dist/modules --extended
```

安装冒烟测试会创建可丢弃的虚拟环境，使用本地模拟模型（无需提供商凭据），检查核心聊天和持久化重放，再安装、运行和卸载解题模块，验证持久化文件，再次检查核心包，然后重装解题模块。扩展模式不安装知识库和掌握路径模块，只安装文档解析、研究和日历模块，验证解析及其缓存、独立研究流程和日历流程。随后逐个移除这些模块，同时验证解题模块和保留的数据。源码隔离测试还会为 25 个模块各启动一个全新的子进程，禁止未声明的导入，并装配各模块提供的功能。
Manim 还需要系统渲染库、FFmpeg，以及用于公式的 LaTeX/dvisvgm。运维人员可将 `DEEPTUTOR_MANIM_PYTHON` 设为独立 Manim 环境中 Python 可执行文件的绝对路径；就绪检查将检查该环境，而不是后端的包。此设置不会安装或启用 `renderer-manim` 模块本身。参见桌面端 README 中的[渲染器配置](../apps/desktop/README.md#optional-manim-renderer)，其中的说明同样适用于源码、wheel 和容器。更改渲染器时，应同时添加渲染和取消测试。
Web 应用仍作为一个前端分发包提供；可独立替换的第三方前端构建包不在此 Python 模块协议的范围内。

## 实现与验证

- [deeptutor/modules/manifests/](../deeptutor/modules/manifests/)
- [scripts/build_modules.py](../scripts/build_modules.py)
- [scripts/check_module_install.py](../scripts/check_module_install.py)
