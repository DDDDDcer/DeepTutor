# 第三方插件开发

[开发手册](README.md) · [工具与能力](TOOLS_AND_CAPABILITIES.md) · [阅读扩展](READING_EXTENSIONS.md)

官方[模块 wheel](MODULES.md) 与 DeepTutor 共用同一个解释器，并使用相同的版本。第三方插件使用独立的清单、审批和生命周期约定。建议从可运行的 [Learning Echo 示例](examples/learning_echo/README.md) 入手。该示例声明了工具、能力、HTTP 路由和静态页面，不需要外部 Python 依赖。

## 清单与注册

插件包须附带静态清单 `deeptutor.plugin.json`，并使用 `deeptutor.plugin/v1` 模式。具体字段见 [`manifest.py`](../deeptutor/plugins/manifest.py) 和[示例清单](examples/learning_echo/learning_echo/deeptutor.plugin.json)。清单声明插件标识和版本、与 DeepTutor 和 API 的兼容性、所需权限、依赖闭包，以及具有明确类型的扩展。未知字段和无效路径会被拒绝。

| 扩展 | 运行时约定 |
| --- | --- |
| `tool`、`capability` | 宿主入口点协议，或经批准的托管 JSON 工作进程 |
| `loop_capability` | 现有的共享循环扩展协议 |
| `reading_extension` | 经服务端验证的阅读上下文和受限的结果类型 |
| `visualizer` | 包内带有类型约束的可视化组件声明 |
| `http_route` | 宿主插件命名空间下的托管工作进程端点 |
| `frontend_page` | 声明的静态资源，在严格的沙箱 CSP 下提供 |
| `persistence_schema`、`app_connector` | 支持经批准的声明和自省；不提供通用的迁移或连接器执行 API |

内置 ID 优先。每种扩展仍遵循自己的类型协议。对于现有的 Python 入口点组，有根清单时遵循该清单的审批结果；新包不应依赖无清单的旧机制。发现插件时只读取元数据，不导入第三方代码。[注册表](../deeptutor/plugins/registry.py)区分可用、待审批、已启用、已禁用、不兼容、故障和已弃用等状态。

## 安装与审批

使用 `deeptutor plugin --help` 查看生命周期命令。托管安装接受本地 wheel，也可从项目随附的 [`catalog.json`](../deeptutor/plugins/catalog.json) 中解析已审核的条目。浏览目录和解析版本不需要联网；显式安装时会下载锁定的构建产物。不支持从任意 URL 安装，也不会自动在后台升级。

目录中的每个构建产物都绑定了 HTTPS wheel URL、SHA-256 摘要、大小和平台元数据。下载阶段会在调用 pip 之前拒绝重定向，以及大小或摘要不匹配的文件。本地生命周期管理会在导入代码之前验证 wheel 内的清单，为该版本创建专用环境，并安装明确声明且仅由 wheel 构成的依赖闭包。它不会修改宿主解释器。

审批结果绑定到规范化后的清单和构建产物标识。批准前请检查当前快照。安装、升级、同版本重装和回滚都会清除之前的审批结果。审批不会自动启用在本地禁用的插件。安装失败时会保留之前的可用状态；保留的版本可用于回滚。若插件由外部方式直接装在宿主环境中，升级后需要重启才能替换已导入的 Python 模块。

生命周期由 [`lifecycle.py`](../deeptutor/plugins/lifecycle.py) 管理，状态保存在运行时的 `data/user/settings/plugins.json`。通过 API 更改生命周期状态需要管理员授权。[插件测试](../tests/plugins/)覆盖清单、构建产物、事务、恢复和审批边界。

<a name="worker-protocol-and-cancellation"></a>

## 工作进程协议与取消

[`runtime.py`](../deeptutor/plugins/runtime.py) 使用插件环境中的 Python 启动工作进程模块。工作进程的声明不得超出已批准清单的范围。旧版工作进程通过标准输入和标准输出交换一条 JSON 请求和一条 JSON 响应。

能力可在描述中声明 `"transport": "ndjson-v1"`。随后它会逐行输出 `{"kind":"event","event":{...}}` 格式的 JSON，最后输出 `{"kind":"complete"}`。事件进入常规的持久化轮次事件流；工作进程不另行提供对外事件流。如果尚未收到完成标记就遇到 EOF，或收到格式错误的帧，则运行失败。请求、帧、输出、标准错误和执行均受限制；队列施加背压。取消时会关闭进程组并等待清理完毕。示例同时支持流式模式和旧版模式。

## HTTP 与静态页面

托管 HTTP 路由使用 `/api/plugins/{plugin-id}{path}`，且不能替换内置路由。宿主在启动工作进程前，会解析托管插件的状态，确认它已获批准、已启用且兼容，并完成身份验证。启用宿主身份验证时，即使插件路由声明为 `public`，也需要有效的宿主会话，不能绕过宿主账号边界。`admin` 策略会额外检查管理员权限。不可用的插件路由返回 404。

工作进程收到的是已声明的请求方法和路径、规范化的查询参数值，以及大小受限的 JSON 请求体，不会收到宿主的 Cookie、Bearer 令牌或身份验证请求头。响应的状态码和 JSON 响应体会经过验证，`Cache-Control` 受限制；重定向和身份验证响应由宿主负责。参见 [API 测试](../tests/api/test_plugins_router.py)。

静态页面需要声明 `deeptutor.plugin-frontend-page/v1` 模式、一个入口和完整明确的资源清单。只能提供插件包内已获批准的常规文件；符号链接和未声明的资源会被拒绝。规范 URL 为 `/api/plugins/{plugin-id}/pages/{extension-id}/`。请保留末尾的斜杠，以便正确解析相对资源路径。

页面在浏览器沙箱中运行，遵守严格的 CSP，其中包括 `connect-src 'none'`。页面不会向宿主构建包注入 React／Next 代码，也不能随意请求宿主 API。参见 [`frontend.py`](../deeptutor/plugins/frontend.py)、[前端测试](../tests/plugins/test_frontend.py)和[页面清单示例](examples/learning_echo/learning_echo/frontend/page.json)。

## 信任边界与验证

权限声明与审批不能替代操作系统沙箱。宿主入口点扩展在宿主解释器中执行；托管工作进程隔离的是 Python 依赖，仍可访问宿主操作系统。请审核实际的包及其依赖。打包的浏览器页面有自己的浏览器沙箱。不支持直接复用 Chrome 扩展。

请验证清单、构建 wheel，测试审批与启用、工作进程和页面，再测试禁用与撤销审批，以及取消一次运行。请使用可丢弃的运行时主目录。参见[测试指南](TESTING.md)和独立的[阅读扩展上下文与结果规则](READING_EXTENSIONS.md)。
