# 开发 DeepTutor

[手册](README.md) · [架构](ARCHITECTURE.md) · [测试](TESTING.md)

## 准备源码开发环境

按照[智能体设置](AGENT_SETUP.md)准备 Python 3.11–3.14 和 Node.js 22 LTS、配置提供方并检查就绪状态。
从源码检出时，所有模块都可用。请先安装外部依赖，再以可编辑模式安装核心包：

```bash
python -m pip install -r requirements/full.txt
python -m pip install -e . --no-deps
python scripts/install_extras.py dev
cd web
npm ci
cd ..
```

使用 `scripts/install_extras.py` 安装源码版的可选依赖。在已按可编辑模式安装的源码环境中再安装功能模块的
Wheel 包，可能导致难以判断实际使用的是哪份源码；请在独立环境中[测试 Wheel 包的生命周期](MODULES.md#validation)。
FFmpeg、LaTeX 等系统可执行文件仍需单独安装，仅使用相应功能时才需要。

更新代码前，先查看 `git status`、当前分支和远程仓库。基于 `dev` 开发；PR 的目标分支请遵循
[贡献规范](../CONTRIBUTING.md)。尽量复用适合当前任务的检出目录；并行工作需要隔离时，使用独立的工作树。
保留与当前任务无关的改动，不要将运行时数据或测试产物纳入 Git。

## 使用独立的运行时主目录

`DEEPTUTOR_HOME` 指向包含 `data/` 的目录，而不是 `data/` 本身。显式指定仅供开发使用的私有主目录，
并让每条命令都使用它。例如，在新开的终端中：

```bash
export DEEPTUTOR_HOME="$HOME/.local/share/deeptutor-dev"
deeptutor init --non-interactive
deeptutor config show
deeptutor module list
```

不要让测试使用现有学习者的运行时环境。内容工作区有独立的存储和授权范围，详见[工作区](workspaces.md)。
应用不会自动加载项目的 `.env` 文件。

## 启动与检查

若要一起启动前后端，请使用 `deeptutor start`，并以输出中显示的实际 URL 为准。
若要启动独立的开发进程，请在两个终端中分别运行 API 和前端，并使用同一个运行时主目录：

```bash
# Terminal 1: API, with reload
deeptutor serve --host 127.0.0.1 --port 8001 --reload
```

```bash
# Terminal 2: frontend, from web/
DEEPTUTOR_API_BASE_URL=http://127.0.0.1:8001 npm run dev
```

选择空闲端口，不要停止无关服务。确认浏览器请求能通过前端代理到达预期的 API。
仅凭前端已监听端口，不能确认提供方、模块或轮次执行已经就绪。
请通过 `deeptutor doctor --format json` 和用户原先的操作进行验证。

## 在职责归属处修改

1. 用最小的合成测试数据复现问题。判断问题归属于适配器、共享运行时、能力、工具、功能状态存储、
   提供方，还是前端的状态呈现。
2. 阅读最相关的实现及其测试。修改 API 时，沿请求处理链路检查请求校验、身份认证、账号及工作区解析、
   持久化、事件，以及界面如何使用这些数据和事件。
3. 在负责该行为的组件中修改，而不是另建运行时、路径解析器、提供方客户端或存储抽象层。
   共享协议应尽量减少导入依赖。
4. 如有影响，更新模块声明、请求契约、提示词和本地化字符串。用负责生成相应文件的脚本重新生成派生文件。
5. 运行[适合本次改动的检查](TESTING.md)，重做用户原先的操作，并在 PR 中说明验证的局限。

启动子进程时，显式传递参数列表并使用 `shell=False`；取消时仍须清理整个进程树。
通过现有的账号和工作区上下文解析存储路径，不要自行构造全局数据路径。
切勿在返回给浏览器的响应中包含凭据或用于重放提供方会话的私有元数据。

## 生成文件与文档

仓库有意将生成的 API 契约、依赖清单和依赖锁文件纳入版本控制。请先更新生成器或权威输入，
再重新生成。`web/.next*`、已安装的依赖、字节码、日志和手动验收产物不纳入版本控制。

面向用户的行为发生变化时，更新手册中对应的主题和 README 链接。
可复用且可执行的示例放在本手册的 [`examples/`](examples/learning_echo/README.md) 下。
确保命令示例可以从仓库根目录运行，并避免使用个人机器上的路径。
