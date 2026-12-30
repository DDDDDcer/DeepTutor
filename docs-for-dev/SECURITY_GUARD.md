# 可选的请求筛查（fastapi-guard）

[开发者手册](README.md) · [相关指南](CONTAINERIZATION.md)

DeepTutor 可以在后端使用 [fastapi-guard](https://github.com/Guard-Core/fastapi-guard) 筛查 HTTP 请求，此功能**默认关闭**。关闭时不会导入该包，中间件栈也保持不变。与其他新增设置一样，下次加载 `system.json` 时，系统会补充一个采用默认值、处于禁用状态的 `security_guard` 配置块；格式错误的配置块会被默认值替换。此规则仅在整个文件可以解析时适用：如果完全无法解析 `system.json`，系统会保留文件原样，仅在当前进程中使用默认值，并记录解析错误，以免拼写错误导致 `security_guard.enabled` 被悄悄重置。

这是应用层的防护措施，用于补充部署在边缘的反向代理、WAF 或防火墙。即使请求绕过这些设施直接到达后端端口，例如直接访问对外发布的 `:8001`、局域网上的 `deeptutor serve` 或隧道转发的后端，该措施仍然有效。

## 筛查内容

对每个 HTTP 请求，依次检查以下事项：

- **IP 列表**：可选的允许列表（仅允许列表中的地址）和拒绝列表。
- **速率限制**：按客户端地址使用滑动窗口，默认每 60 秒允许 300 次请求。
- **临时封禁**：多次触发攻击模式匹配的地址会被暂时封禁。
- **攻击模式扫描**：检查 URL 路径、查询字符串和请求头中的 XSS、SQL 注入、路径遍历等模式。匹配时返回 `400`。由于浏览器会在 `Referer` 中发送页面地址，而 guard-core 4.4.0 会将其中的本地主机及局域网地址判为异常，因此目前禁用了 `ssrf` 类别，不筛查 SSRF 模式。待引擎发布修复后再评估是否启用。

请求因速率限制被拒绝时返回 `429`，因 IP 列表或临时封禁被拒绝时返回 `403`。防护中间件位于 `CORSMiddleware` 内层，因此这些响应仍带有 CORS 响应头，浏览器能显示实际状态码，而不是只显示笼统的 CORS 错误。

## 不涵盖的事项

- 不读取请求体。提示词、文档和聊天消息都是自由文本，因此关闭了请求体扫描（`detection_scan_body=False`）。
- 只筛查 HTTP 请求，不筛查 WebSocket 握手（`/ws`）。
- 不使用 Redis。每个后端进程独立计数，因此 `backend_workers` 大于 1 时，实际限制最高可达 `rate_limit` 乘以工作进程数。
- 不添加安全响应头、不处理 CORS，也不发送遥测数据（`security_headers`、`enable_cors` 和 `enable_agent` 均已关闭）。

在 fastapi-guard 8.1.1 / guard-core 4.4.0 中，有两项需要注意的引擎行为（后续版本可能有变化）：引擎默认 `exclude_paths` 中的路径（`/docs`、`/redoc`、`/openapi.json`、`/openapi.yaml`、`/favicon.ico`、`/static`）只跳过攻击模式扫描，仍受速率限制和 IP 列表约束；允许列表中的地址则同时跳过攻击模式扫描和速率限制。

## 启用请求筛查

1. 在运行服务端的环境中安装可选防护依赖：

   ```bash
   # Source checkout:
   python scripts/install_extras.py guard
   # Wheel environment with the server already installed:
   python -m pip install "deeptutor[guard]"
   ```

   在 Docker 中，与其他可选依赖一样，在服务中设置 `DEEPTUTOR_EXTRAS: "guard"`（见 [CONTAINERIZATION.md](CONTAINERIZATION.md)）。

2. 在 `data/user/settings/system.json` 中启用此功能：

   ```json
   {
     "security_guard": {
       "enabled": true,
       "rate_limit": 300,
       "rate_limit_window": 60,
       "trusted_proxies": ["127.0.0.1", "::1"],
       "exempt_ips": ["127.0.0.1", "::1"],
       "whitelist": [],
       "blacklist": []
     }
   }
   ```

   在 Docker 之外，也可通过进程环境变量覆盖这些配置：`DEEPTUTOR_GUARD_ENABLED`、`DEEPTUTOR_GUARD_RATE_LIMIT`、`DEEPTUTOR_GUARD_RATE_LIMIT_WINDOW`、`DEEPTUTOR_GUARD_TRUSTED_PROXIES`、`DEEPTUTOR_GUARD_EXEMPT_IPS`、`DEEPTUTOR_GUARD_WHITELIST` 和 `DEEPTUTOR_GUARD_BLACKLIST`（地址列表使用逗号分隔的 IP 或 CIDR 网段）。Docker 入口脚本会忽略进程环境变量覆盖，因此请在容器中使用 `system.json`。

3. 重启后端。

如果 `enabled` 为 `true`，但未安装 `fastapi-guard`，后端会拒绝启动并提示安装方法。无效的 IP 或 CIDR 条目也会导致启动失败。

### 设置合适的速率限制

限制会计算同一客户端地址发出的**每个** HTTP 请求，包括前端后台轮询请求（部分面板每 1 至 5 秒轮询一次）。每 60 秒 300 次的限制能容纳同时打开多个面板的情况；而 fastapi-guard 8.1.1 在没有配置时采用的每 60 秒 10 次，正常使用就可能触发。Next.js 前端自行提供静态资源，这些请求不会到达后端，因此不计入限额。

## 客户端地址与代理

防护中间件根据请求的套接字对端地址识别客户端。只有当对端列在 `trusted_proxies` 中（默认仅包含回环地址）时，才信任 `X-Forwarded-For`；其他对端发来的 `X-Forwarded-For` 都会被忽略。

Uvicorn 也可以在应用收到请求前根据 `X-Forwarded-For` 和 `FORWARDED_ALLOW_IPS` 重写对端信息，这可能让客户端自行指定其身份。DeepTutor 所有启动方式均已传入 `proxy_headers=False` 或 `--no-proxy-headers`（`deeptutor/api/run_server.py`、`deeptutor_cli/main.py`、`deeptutor/runtime/launcher.py` 以及 `Dockerfile` 中的两条启动命令），因此防护中间件获取的是真实对端。`tests/api/test_security_guard.py` 通过 `uvicorn.Config(...).load()` 验证这一点。

如果手动启动后端，请保留此参数：

```bash
python -m uvicorn deeptutor.api.main:app --host 0.0.0.0 --port 8001 --no-proxy-headers
```

如果后端前面有反向代理，请将代理地址加入 `trusted_proxies`，否则所有客户端都会被识别为代理本身。为帮助发现这种情况，防护中间件在封禁私有地址时会发出警告。

双栈监听：使用 guard-core 4.4.0 时，以 IPv4 映射格式报告的对端地址（例如监听双栈 `::` 时的 `::ffff:a.b.c.d`）不会与 `trusted_proxies` 中的 IPv4 条目匹配。这样，反向代理设置的 `X-Forwarded-For` 会被忽略，所有客户端共用该代理的限额。默认启动方式监听 `0.0.0.0`，不会受到影响。如果监听 `::`，请同时列出每个代理的映射地址形式，例如 `["10.0.0.0/8", "::ffff:10.0.0.0/104"]`（已在 guard-core 4.4.0 上验证，并有测试覆盖）。后续版本的 guard-core 可能不再需要这样配置。

**随附的前端。** Next.js 代理（`web/proxy.ts`）会从浏览器请求中删除 `X-Forwarded-For` 和其他转发头（`web/lib/backend-forward.ts`），也不会添加浏览器地址。经由该代理到达后端的请求均来自前端自身地址（默认部署中为回环地址），不带转发头。共享限额会让所有用户一起受到限流，因此 `exempt_ips`（默认为 `127.0.0.1` 和 `::1`）豁免了该地址的速率限制。经由前端的请求仍会进行攻击模式扫描和拒绝列表检查，但不受速率限制。按客户端计数的限制适用于直接到达后端的请求，以及通过已加入 `trusted_proxies` 且设置了 `X-Forwarded-For` 的反向代理到达后端的请求（当 `exempt_ips` 包含回环地址时，带有 `X-Forwarded-For` 的回环请求仍会按转发头中的客户端地址计入限额）。`exempt_ips` 只跳过速率限制：拒绝列表、临时封禁和攻击模式扫描仍适用于其中的地址。防护中间件不会封禁回环地址。

**在随附前端中使用允许列表。** 设置 `whitelist` 后，如果列表中没有回环地址，来自前端的流量（回环地址）就会被拒绝。使用随附前端时，请将 `127.0.0.1` 和 `::1` 加入 `whitelist`。由于前端不会传递浏览器地址，此时允许列表和拒绝列表只能按客户端地址管控对后端的直接访问。

## 实现与验证

- [deeptutor/api/security_guard.py](../deeptutor/api/security_guard.py)
- [tests/api/test_security_guard.py](../tests/api/test_security_guard.py)
