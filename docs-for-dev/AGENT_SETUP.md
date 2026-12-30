# 使用智能体安装 DeepTutor 并排查故障

[开发手册](README.md) · [开发指南](DEVELOPMENT.md) · [模块](MODULES.md) · [存储](DATA_STORAGE.md)

本指南面向为用户安装、配置和验证 DeepTutor，或排查现有安装问题的外部智能体。
如果已有安装遇到问题，请先看[故障排查](#6-troubleshooting)，不要重复安装。
CLI 概览见 [SKILL.md](../SKILL.md)。此流程需要访问终端和文件，无需 MCP 或特定智能体的插件。

## 1. 明确安装目标

只询问尚未明确的信息；等待答复时，先做不依赖这些信息的准备工作：

- 安装目录，以及是否已有 DeepTutor 源码检出目录。
- 需要完整 Web 应用还是仅使用 CLI；如果按 README 中的安装提示发起任务，默认安装完整应用。
- 目标版本或分支。本指南针对当前 `dev` 分支，包括 1.7.0 的模块化布局；旧稳定版请查阅对应版本的文档。
- LLM 服务提供商、确切的模型 ID，以及任何自定义或本地端点。
- 凭据来源：现有环境变量、用户指定的本地私密文件，或服务提供商的登录流程。不要在聊天中索要密钥。
- 当前是否需要知识库或 RAG；两者都需要嵌入模型。搜索是可选的。

尽量复用合适的源码检出目录和环境，保留本地改动及设置。
使用用户现有的 `DEEPTUTOR_HOME`，或明确指定一个运行目录。
运行目录包含 `data/`，并不等于 `data/` 本身，也不是存放学习材料的内容工作区。

## 2. 克隆并安装

全新安装当前 `dev` 分支的完整应用（以 macOS/Linux 为例）：

```bash
git clone --branch dev https://github.com/HKUDS/DeepTutor.git
cd DeepTutor
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements/full.txt
python -m pip install -e . --no-deps
cd web
npm ci
cd ..
```

此流程使用 Python **3.11–3.14** 和 **Node.js 22 LTS**。创建环境前请先确认实际使用的解释器，因为 `python3` 可能指向较旧版本。
在 Windows 上，请使用受支持的 `py -3.X` 和 `.venv\Scripts\Activate.ps1`。
如果 shell 状态不会在工具调用之间保留，请使用绝对路径调用环境中的 Python 和 `deeptutor`，并为每个进程传入环境变量。

如果只需从源码使用 CLI，请保留上述 Python 安装步骤，跳过 Node/npm。
源码目录会暴露所有检入仓库的模块，因此仍需安装这些模块的 Python 依赖。
在 1.7.0 的软件包布局中，`deeptutor` 提供最小 CLI，`deeptutor-cli` 是同一核心包的兼容别名。按需添加功能模块即可；已发布的 1.6.15 软件包采用的是另一种布局。

在 1.7.0 的软件包布局中，请使用 `python -m pip install "deeptutor[full]"` 安装完整 Web 应用。
不带扩展项的 `deeptutor` 包含核心聊天功能、CLI 和 SDK，但不包含服务端或 Web 资源。
开发版本请按上面的源码流程安装，或使用[模块](MODULES.md)中介绍的本地 wheel 包。

从 1.6.15 升级时，先停止 DeepTutor，备份现有运行目录，并继续使用原来的 `DEEPTUTOR_HOME`。
要安装 1.7.0，请运行 `python -m pip install --upgrade "deeptutor[full]==1.7.0"`，然后在重启前运行 `python -m pip check` 和 `deeptutor module list`。
如果装有旧版 `deeptutor-cli`，请**先**用 `python -m pip uninstall deeptutor-cli` 卸载，再安装新版软件包。
旧版 wheel 包拥有共享的 Python 文件，一条命令直接升级可能会删除刚装好的核心包文件。
卸载不会删除运行目录中的数据。之后可以在安装命令中加上 `deeptutor-cli==1.7.0`，安装仅包含元数据的新兼容别名。
如果只迁移 CLI，移除旧版 CLI 后安装 `deeptutor-cli==1.7.0`，再按需安装功能模块。

已经安装的 1.6.x 版本会通过更新按钮调用旧版更新进程，新版本无法追溯修改其安装方案。
请使用上述手动迁移流程。如果更新后只剩核心包，需要恢复带可选解析功能的完整应用，请在同一个 Python 环境中安装 `"deeptutor[full,parse]==<target-version>"`，保留运行目录，并在重新启动前运行就绪检查。
除非明确需要，否则不要安装 Manim 的原生依赖。
当前更新器会为核心包和所有已安装的功能包统一锁定版本，并记录重启时的就绪检查失败；它不会自动将仅核心安装扩展为完整应用。

在 1.7.0 中，升级不带扩展项的 `deeptutor` 只会选中核心包。要保留完整应用功能，请使用 `[full]`。
升级期间不要重置设置或更换运行目录。如果已有源码检出目录，请先检查其分支、提交和本地改动，不要为了套用此示例而擅自切换分支或替换环境。


## 3. 无交互初始化

初始化、配置、诊断和启动都应使用同一个运行目录。本示例使用源码根目录；如果用户已有运行目录，请继续使用原目录：

```bash
export DEEPTUTOR_HOME="$PWD"
deeptutor init --non-interactive
deeptutor config providers
```

`init --non-interactive` 会补齐缺失的默认配置，保留已保存的设置，不选择模型，也不联系服务提供商。
也可以传入 `--cli`，两种模式都不会启动向导。初始化本身并不表示模型已经就绪。

`config providers` 会以 JSON 格式列出受支持的 LLM、嵌入和搜索服务提供商，以及默认端点和 LLM API 格式。请使用其中列出的提供商 ID。
`init`、`config apply` 和 `config show` 也接受 `--home PATH`；执行其他命令时，请始终使用同一个 `DEEPTUTOR_HOME`。

## 4. 应用配置

从服务提供商的流中读取数据时，默认空闲超时为 90 秒。
可在 `data/user/settings/system.json` 中设置 `llm_stream_idle_timeout_seconds`，取值会限制在 30–1800 秒之间。
进程环境变量 `DEEPTUTOR_STREAM_IDLE_TIMEOUT_SECONDS` 优先于已保存的设置。
无效值会回退到 90 秒；改动在下一次调用服务提供商时生效，无需重启。

编写一个 UTF-8 编码的 JSON 文件（如 `setup.json`），将模型占位符替换为用户选定的模型：

```json
{
  "llm": {
    "provider": "openai",
    "model": "YOUR_MODEL_ID",
    "api_key_env": "DEEPTUTOR_SETUP_LLM_KEY"
  },
  "system": {
    "backend_port": 8001,
    "frontend_port": 3782
  }
}
```

`api_key_env` 指定的变量必须存在于 CLI 进程的环境中。
从用户授权的来源读取变量值，不要将其输出。JSON 中填写的是变量名，不是密钥本身。
读取到的密钥会保存在 DeepTutor 的私有设置中，供后续启动使用。项目根目录的 `.env` 文件不会自动加载。

```bash
deeptutor config apply setup.json --check
deeptutor config apply setup.json
deeptutor config show
```

`--check` 会检查输入、服务提供商、指定的凭据、端点和端口冲突，不写入设置，也不联系服务提供商。
两种模式均输出 JSON；输入无效时以状态码 2 退出。正式应用配置时，会为每项提供的服务选用专用的 **Agent Setup** 配置档案。
重复执行会更新同一批档案，其他档案以及未指定的服务和设置均保持不变。
每次都要提供完整的档案，包括凭据引用。端口改动会在重启后生效。

| 配置节 | 必填字段 | 可选字段 |
| :--- | :--- | :--- |
| `llm` | `provider`、`model` | `base_url`、`api_key_env`、`api_version`、`api_format` |
| `embedding` | `provider`、`model` | `base_url`、`api_key_env`、`api_version`、正整数 `dimension` |
| `search` | `provider` | `base_url`、`api_key_env` |
| `system` | 至少一个端口 | `backend_port`、`frontend_port`（1–65535 之间的整数，且不能相同） |

通过密钥认证的远程 LLM 或嵌入服务提供商必须设置 `api_key_env`；本地、OAuth 和 `custom` 端点可省略。
搜索服务的要求请以 `config providers` 为准。没有默认端点的提供商必须设置 `base_url`。
LLM API 格式有 `auto`、`openai_chat`、`openai_responses` 和 `anthropic`，可用值取决于提供商支持的格式列表。
未知字段、直接填写密钥的 `api_key` 字段，以及 URL 中的凭据均会被拒绝。仍可在 Web 设置中配置高级选项和其他服务类型。

要使用知识库或 RAG，还需配置一个可访问的嵌入模型，例如：

```json
{
  "embedding": {
    "provider": "openai",
    "model": "text-embedding-3-small",
    "api_key_env": "DEEPTUTOR_SETUP_EMBEDDING_KEY",
    "dimension": 1536
  },
  "search": { "provider": "duckduckgo" }
}
```

嵌入服务的 `base_url` 为完整端点，例如 `https://api.openai.com/v1/embeddings`；模型目录与 Web 界面采用相同的规范化规则。
如果要更改现有知识库的嵌入模型或维度，请做好重建索引的准备。
LlamaIndex 也支持不指定维度：成功发布固定维度索引后，会记录已存储的向量维度，并在未变更的所选目录条目中记录 `observed_dimension`，但不会更改共享的请求维度。
如果能核实旧索引的原始标识和实际存储的维度，补填原先空缺的维度无需重建索引。
旧版兼容性探测只会在限定大小内读取 JSON，或检查固定大小的 Flat FAISS 文件头；不受支持、JSON 超出大小限制或无法读取的存储仍视为未验证。
未绑定模型目录而直接调用 LlamaIndex 的代码会保留原有签名，并单独记录观测到的维度。
不需要搜索时可省略，或选用 `none` 禁用。DuckDuckGo 无需密钥；是否可用取决于用户的网络。

使用本地 Ollama 时，配置 `{"llm":{"provider":"ollama","model":"YOUR_LOCAL_MODEL"}}`，并确认 Ollama 正在运行且模型可用。

使用 OAuth 时，先应用 `config providers` 中的提供商 ID 和模型，再在同一运行目录下运行该提供商已有的登录命令。登录交互由用户完成：

```bash
deeptutor provider login openai-codex
# Other supported flows: github-copilot, codebuddy
```

OpenAI Codex 使用 DeepTutor 自己的 OAuth 凭据，不会自动复用外部智能体的登录状态。登录不会选定模型。

## 5. 验证并启动

```bash
python -m pip check
deeptutor module list
deeptutor doctor --format json
deeptutor doctor --online --format json
```

`pip check` 检查依赖是否一致。用 `module list` 检查用户所需的模块：已安装、已启用和已就绪是不同的状态。
Web 应用需要 server 和 web；RAG 需要 knowledge 和 parsing；可选能力需要提供该能力的模块。仅核心安装有意省略这些模块。
源码安装使用 `module enable/disable`；wheel 包安装也支持 `module install/uninstall`。
变更模块前先停止 DeepTutor，尚未发布的模块可通过 `--wheelhouse /path/to/wheels` 安装。详见[模块](MODULES.md)。

`doctor` 检查本地就绪状态；`doctor --online` 会发起一次小规模的真实模型请求，可能产生服务用量。
查看退出状态和必需检查项中的失败项。能修复的先修复，再重跑受影响的检查。仅保存设置并不能证明系统已经就绪。
LLM 探测不会验证可选的嵌入服务。用户需要 RAG 时，还应在设置中测试嵌入服务的连接，并导入、搜索一份经用户批准的小文档。

完整应用的启动命令：

```bash
deeptutor start --detach --no-browser
```

读取启动器报告的实际 URL，验证后端 `/health/ready`，并确认前端正常响应。
后端默认为 `http://127.0.0.1:8001`，前端默认为 `http://127.0.0.1:3782`；如有不同，请使用实际报告的端口。
失败时检查启动器日志。请通过 `config apply` 选择空闲端口，而不是停止无关进程。
如果只用 CLI，请跳过 Web 启动，直接验证对话轮次能否执行：

```bash
deeptutor run chat "Reply with a short greeting." --format json
```

这条命令同样使用已配置的模型。请确认收到成功的响应且轮次已完成，不要只看退出码是否为零或首个流式事件是否到达。

每个运行目录只应有一个负责执行对话轮次的进程。
当 `deeptutor start` 的后台实例仍在运行时，不要用相同的 `DEEPTUTOR_HOME` 执行 CLI 轮次（`deeptutor run chat` 或 REPL）：默认使用内存协调器时，服务端的恢复扫描看不到 CLI 进程的租约，会以 `worker_lost` 判定正在执行的轮次失败，在 CLI 中表现为 `Turn event conflict`（#2168）。
请先用 `deeptutor stop` 停止应用，或者在启动 Web 应用前完成这次验证。

最后向用户说明源码检出目录和环境、运行目录、服务提供商和模型（不含凭据）、已通过的检查、Web URL 或 CLI 调用方式，以及还需要用户完成的操作。
如果应用在后台运行，请给出使用同一运行目录执行的 `deeptutor stop` 命令。
如果凭据或网络访问阻碍了验证，请明确指出哪些步骤未完成，不要宣称设置已完成。

<a name="6-troubleshooting"></a>

## 6. 故障排查

按以下流程调查用户遇到的问题。根据证据选择检查项，不必每次都运行所有命令。

1. **确认运行实例并复现问题。** 确认安装方式、已安装版本或源码提交、当前 Python 环境、运行目录和实际服务 URL。
   对于 Docker，要区分容器内和宿主机上的路径及端口。询问哪个操作失败了、预期结果是什么、大致发生时间，以及近期是否有相关改动。
   确保 CLI 检查和用户指向同一个实例、账号和工作区；另一个安装实例运行正常，对定位当前故障帮助不大。

2. **收集足以定位问题的最少信息。** 可用 `config show` 和 `doctor` 查看配置和就绪状态，用 `doctor --online` 发起真实 LLM 请求，或用 `doctor runtime` 检查轮次协调、会话存储及迁移预检。
   两种 doctor 模式都可以加上 `--format json`。逐项检查结果：顶层出现 `ok: true`，并不排除 RAG 等可选检查失败。
   LLM 探测通过不代表嵌入、搜索、工具或浏览器连接也正常。

3. **沿故障操作经过的各层追踪。** 从可见的症状入手，确定操作走到了哪里：浏览器 → API → 对话轮次或能力 → 服务提供商、工具或存储。
   面对界面问题，检查浏览器控制台和网络错误，再根据时间以及可用的 `request_id`、`session_id` 或 `turn_id` 对照服务端日志。
   后台启动时请查阅 `<runtime-home>/data/user/runtime/launcher.log`；应用日志通常位于 `data/user/logs/deeptutor.jsonl`，具体取决于日志设置。
   容器部署可能还需要查看容器输出。只读取与问题直接相关的一小段内容，并在分享前移除凭据和私密内容。

4. **一次验证一个假设。** 将失败操作缩减为最小复现步骤，对比正常路径与故障路径。
   例如，在两边使用等效设置和上下文的前提下，如果 CLI 轮次成功而 Web 轮次失败，应重点检查浏览器到 API 的路径。
   使用 `--help`、`plugin info` 和当前检出的源码继续调查。
   根目录的 `AGENTS.md` 概述了系统架构，可以从 `deeptutor_cli/`、`deeptutor/api/`、`deeptutor/runtime/`、`deeptutor/capabilities/`、`deeptutor/services/` 和 `web/` 入手。
   在下结论前，确认源码与安装版本一致。

5. **做针对性修复，并验证原操作。** 保留现有数据和配置，不要把全面重装、重置或重建知识库作为试探手段。
   改动后重新执行用户原先失败的操作，不要只做通用健康检查。将实际观察和推测分开报告。
   如果问题仍未解决，请简要交接：环境与版本、复现步骤、预期与实际行为、脱敏后的相关错误、已尝试的检查，以及接下来值得调查的方向。

## 实现与验证

- [deeptutor_cli/setup_config.py](../deeptutor_cli/setup_config.py)
- [deeptutor_cli/doctor.py](../deeptutor_cli/doctor.py)
- [tests/cli/test_agent_setup.py](../tests/cli/test_agent_setup.py)


### 旧版文本编码

知识库文本和聊天附件优先使用 UTF-8。对于旧版 Windows ANSI 文件，导入器会根据账号的界面语言选择编码：土耳其语界面在 UTF-8 之后优先尝试 Windows-1254；其他语言设置保留 GBK/GB18030 回退，并在 Latin-1 之前尝试 Windows-1252。
这能正确解码 `Çiçek` 等土耳其语文本，因为其字节序列也可能是有效的中文编码。仅凭字节无法区分这些编码。
如果旧文件集包含多种语言，请在上传前将文件转换为 UTF-8。Python 调用方可以向 `FileTypeRouter.decode_bytes` / `read_text_file` 传入 `encoding="cp1254"` 或 `encoding="gbk"`，指定严格使用某种编码。
解码流程不会改写上传的原文件。

### 侧边对话与独立提问

侧边对话始终附属于其主对话。在同一账号下重新加载页面时，已打开且保存过消息的侧边对话标签页会恢复；命令面板也能找到其他对话下的侧边对话。
如果想独立提问并附加图片或文件，而不带入主对话的上下文，请新建普通对话并在那里添加材料。
空白侧边标签页在发出第一条消息前没有保存到服务器的会话，因此不会恢复。要移动侧边对话，请移动它所属的主对话。

### 恢复卡住的掌握路径

打开主题大纲并选择受影响的知识点。选择 **I already know this — advance** 可自行确认已掌握该知识点，也可以附上备注。
该知识点会以 **Confirmed by you** 计入路径进度，原始评估证据仍会保留，对应目标的待答题目则会被解除占用。
选择 **Return to assessment** 可撤销本人确认。

如果题目缺失或无法使用，请选择 **Skip this knowledge point for now**。
即使未生成题目卡片，此操作也会解除对该待答题目的占用，但不会将该知识点标记为已掌握。
其他符合条件的目标会优先安排；暂缓的目标仍未完成，并会在没有其他符合条件的目标时重新出现。
跳过所有剩余目标不会完成整条路径。这些操作会先停止正在进行的辅导轮次，再更改路径，且不需要调用模型。


### 服务提供商的进度检测与书籍编辑

Responses 流运行期间，必须在 300 秒内取得实质进展，这一限制独立于 90 秒的读取超时。重复的生命周期事件或序列号不会延长该时限。
第一版同操作恢复适配器仅支持 OpenAI 官方 Responses 端点，且原请求必须已经显式选择 `store=true`。
DeepTutor 仍默认使用 `store=false`，恢复流程绝不会启用数据留存。
查询总时限为 30 秒（每次查询 8 秒），本地流的清理时限为 2 秒。
已完成的输出会依据此前观察到的输出前缀和原始工具标识进行核对和整合。
如果无法确定创建请求的结果、不支持检索，或者结果仍在等待中或无法访问，对话轮次会以 `provider_operation_paused` 停止，不会自动发起替代操作，也不会强行继续教学。
系统不保证远端操作已取消。此初版仅在当前调用仍在执行时尝试恢复，不会在进程重启后重新接续服务提供商的任务。
实验性的 TypeScript 适配器采用相同的进度停止机制，但没有检索适配器。这些行为约定通过模拟传输层测试覆盖，不使用真实模型调用验证。

在生成的书籍中，可使用 **Edit book structure** 预览对章、节结构的修改；新建的空白小节会在打开时生成内容。
可在页面聊天中使用 `propose_book_edit` 提出针对小节或文本块的编辑建议，但不能直接应用编辑。
读者需查看差异，然后选择 **Apply reviewed edit**。
每条提案都会保留来源会话、轮次及修订版本，并遵循该书的访问策略。
如果最近一次编辑的内容此后未发生变化，可以撤销该编辑；若已有后续编辑或生成操作，则需重新预览，以免覆盖较新的内容。
中断的应用操作会保留回滚日志，并在下一次编写操作前完成恢复。
编辑结构前，请暂停正在进行的书籍生成任务。
