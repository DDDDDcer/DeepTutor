# DeepTutor 容器化部署

[开发手册](README.md) · [智能体安装指南](AGENT_SETUP.md) · [存储](DATA_STORAGE.md)

本文介绍如何使用容器镜像部署 DeepTutor，包括推荐的 `docker run` 方式、采用只读根文件系统的加固版无根 Podman 方式、运行时配置、可选的 PocketBase 边车服务，以及默认安全配置背后的考虑。

如需通过 PyPI 或源码安装，请参阅项目的 [README.md](../README.md)。本文只介绍如何运行已发布的镜像。

---

## 概览

发布的 `ghcr.io/hkuds/deeptutor` 镜像基于 `python:3.11-slim`，在同一个容器内由 `supervisord` 管理 FastAPI 后端（`:8001`）和 Next.js 前端（`:3782`）。容器内的私有运行数据目录（`/app/data`）存放设置、凭据、数据库、记忆、知识库和日志。默认的内容工作区也在该目录中，但也可单独挂载到 `/workspace`。对运行数据目录以及任何单独挂载的内容工作区使用绑定挂载，可使两者在重启后保留。

镜像支持以下三种部署方式：

1. **`docker run`**：最简单的方式。以有根模式运行，根文件系统可写，只在 `/app/data` 上设置一个绑定挂载。
2. **`docker compose`**（`docker-compose.yml`）：使用同一镜像，另加 PocketBase 和沙箱执行器两个边车服务。仍以有根模式运行，根文件系统可写。
3. **`podman compose -f compose.yaml`**：加固方式。以无根模式运行（`userns_mode: keep-id`），根文件系统只读，以 tmpfs 替代需要写入的系统目录，并绑定挂载 `./data`。

第三种部署方式能够运行，关键在于前端构建产物不再包含 API 地址。具体来说：

- 构建产物不含 `NEXT_PUBLIC_API_BASE` 占位符，也不对构建结果执行 `sed -i`。`web/lib/api.ts` 导出的 `apiUrl` 和 `wsUrl` 都只有一行，原样返回传入的路径，因此浏览器通过前端请求相对路径（`:3782/api/...`）。
- `web/proxy.ts` 拦截 `/api/*` 和 `/ws/*` 请求，并在收到请求时将其重写到 `DEEPTUTOR_API_BASE_URL`。容器入口脚本每次启动时都从 `data/user/settings/system.json` 读取并设置该环境变量。
- `start-frontend.sh` 设置 `PORT`/`HOSTNAME`，然后通过 `exec` 运行 `node /app/web/server.js`，不改动构建产物。
- `supervisord` 以 root 身份作为 PID 1 运行，并通过各程序的 `user=` 指令，让前后端以非 root 用户 `deeptutor`（UID 1000）的身份运行，确保应用进程不以 root 身份运行。宿主机使用 `userns_mode: keep-id` 时，该 UID 映射到宿主机当前用户的 UID；使用普通的 `docker run` 时，它只是容器内的普通非特权用户。

下文分别介绍各部署方式的具体步骤。

---

## Docker（默认）

这是最简单的部署方式：一个容器、一个私有数据卷和一个端口映射。

```bash
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 \
  -v deeptutor-data:/app/data \
  ghcr.io/hkuds/deeptutor:latest
```

打开 <http://127.0.0.1:3782>。容器在首次启动时创建 `/app/data/user/settings/*.json`；请在 Web 设置页面配置模型服务提供商。配置、API 密钥、日志、工作区文件、记忆和知识库都保存在名为 `deeptutor-data` 的数据卷中。

<a name="unraid--nas-bind-mounts-puid--pgid"></a>

### Unraid / NAS 绑定挂载（PUID / PGID）

Unraid 和许多 NAS 模板的应用数据目录归宿主机上的某个用户所有，其 UID **不是** 1000，常见的是 `nobody:users` = 99:100 或某个具名的共享目录用户。这些宿主机还会在重启时撤销容器内 `chown` 所做的更改。镜像仍让前后端以非 root 用户 `deeptutor` 的身份运行；入口脚本会重新映射该用户的 UID/GID，使其与挂载卷匹配：

```bash
docker run --rm --name deeptutor \
  -e PUID=99 -e PGID=100 \
  -p 127.0.0.1:3782:3782 \
  -v /mnt/user/appdata/deeptutor:/app/data \
  ghcr.io/hkuds/deeptutor:latest
```

如果运行用户仍无法写入 `/app/data`，入口脚本会**退出**并提示所有者和权限模式，而不是继续启动后才报出 `Knowledge base not initialized (llamaindex)`。无根 Podman 会跳过重新映射（因为没有 `CAP_SETUID`），继续使用当前用户。`PUID=0` / `PGID=0` 会被拒绝，确保应用不会以 root 身份运行。

### 选择宿主机上的内容工作区

应用数据挂载点包含私有设置、凭据、数据库、记忆和其他运行状态。请将这些数据与智能体可读取的**内容工作区**分开。要向容器提供宿主机目录，请将其挂载到固定路径 `/workspace`，并将部署锁定到该路径：

```bash
mkdir -p "$PWD/deeptutor-workspace/outputs"
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 \
  -v deeptutor-data:/app/data \
  -v "$PWD/deeptutor-workspace:/workspace" \
  -e DEEPTUTOR_WORKSPACE_ROOT=/workspace \
  -e DEEPTUTOR_WORKSPACE_ALLOWED_ROOTS=/workspace \
  ghcr.io/hkuds/deeptutor:latest
```

如果使用随项目提供的 Compose 文件：

```bash
DEEPTUTOR_WORKSPACE_HOST=/absolute/host/folder \
  python scripts/docker_compose.py -f docker-compose.yml up -d
```

辅助脚本会在 Compose 启动前创建宿主机目录及其 `outputs/` 子目录，避免绑定挂载的目录归 root 所有。如果未设置该变量，则使用 `./data/user/workspace`。容器始终使用 `/workspace`，因此已保存的设置和提供给模型的路径可以在不同宿主机之间移用。这一选项在启动或部署时确定，并在 **Settings → Workspace** 中显示为已锁定。

使用 `docker-compose.yml` 时，沙箱执行器会获得只读的内容目录树，以及用于 `/workspace/outputs` 的可写覆盖层；它无法访问 `/app/data`、用户设置和凭据。因此，生成的程序可读取选定内容，但只能写入当前轮次的输出。单容器和无根 Podman 方式会使用容器中可用的最强隔离后端，并在工作区设置中显示实际隔离级别。

注意事项：

- **只需发布 `3782`。** 浏览器只与前端源（`:3782`）通信。Next.js 中间件（`web/proxy.ts`）在收到请求时读取 `DEEPTUTOR_API_BASE_URL`（默认 `http://localhost:8001`），将所有 `/api/*` 和 `/ws/*` 流量转发到**容器内**的 FastAPI 后端。界面正常工作**不需要**将 `:8001` 暴露给宿主机。发布 `:8001`（`-p 127.0.0.1:8001:8001`）是可选的，仅在通过 curl、脚本直接访问 API 或调试时有用。
- **更换宿主机端口：** 修改每个 `-p host:container` 映射的左侧（例如 `-p 127.0.0.1:8088:3782`）。如果修改了 `data/user/settings/system.json` 中的容器端口（`backend_port`、`frontend_port`），请重启容器，并相应更新每个映射的右侧。
- **后台运行：** 添加 `-d`，然后用 `docker logs -f deeptutor` 实时查看日志、用 `docker stop deeptutor` 停止容器，并在重新使用同一名称前执行 `docker rm deeptutor`。`deeptutor-data` 数据卷会在重启后保留私有运行数据和默认内容工作区；单独挂载的内容工作区则保留在宿主机上的原路径。

<a name="temporary-local-codex-oauth-bridge"></a>

### 临时本地 Codex OAuth 桥接

OpenAI Codex 会将浏览器重定向到固定的回环端口 `1455` 或 `1457`。默认的容器网络与宿主机的回环接口隔离，因此只需在登录期间将这两个端口映射到 Web 前端。启动临时桥接前，必须确认宿主机上的这两个端口均未被占用。

使用 `docker run` 时，请先停止常规容器，再临时使用同一镜像和数据卷运行，并额外添加两条仅绑定回环地址的端口映射：

```bash
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 \
  -p 127.0.0.1:1455:3782 \
  -p 127.0.0.1:1457:3782 \
  -v deeptutor-data:/app/data \
  ghcr.io/hkuds/deeptutor:latest
```

使用 Compose 时，在平时使用的基础文件之外加上同一个临时覆盖文件：

```bash
# Source build with sidecars
python scripts/docker_compose.py \
  -f docker-compose.yml -f compose.codex-oauth.yaml \
  up -d --force-recreate deeptutor

# Pre-built GHCR image
python scripts/docker_compose.py \
  -f docker-compose.ghcr.yml -f compose.codex-oauth.yaml \
  up -d --force-recreate deeptutor

# Rootless Podman
podman compose -f compose.yaml -f compose.codex-oauth.yaml \
  up -d --force-recreate deeptutor
```

通过 **Settings → Models → OpenAI Codex → Sign in with Codex** 完成登录。状态变为 **Connected** 后，停止临时 `docker run` 容器，改回上面的常规命令。对于 Compose，重新执行不带 `compose.codex-oauth.yaml` 的同一基础命令；保留 `--force-recreate deeptutor`，以移除临时端口绑定。

这样会释放宿主机端口 `1455` 和 `1457`，凭据仍会保留在持久化的 `/app/data/system` 目录树中。每条回调映射都必须绑定到 `127.0.0.1`，切勿暴露在局域网或公共接口上：覆盖文件会在这两个端口发布**整个**前端，并非只有 `/auth/callback`。如果手动执行 `docker run`，且容器内前端端口不是 `3782`，请修改映射右侧的 `3782`；`scripts/docker_compose.py` 会处理已配置的自定义端口。对于单容器安装，如果不允许模型生成的代码与密钥处于同一容器信任边界内，请将 `sandbox_allow_subprocess` 设为 `false`。

<a name="one-time-migration-docker-composeghcryml-now-mounts-all-of-data"></a>

### 一次性迁移：`docker-compose.ghcr.yml` 现已挂载整个 `./data`

`docker-compose.ghcr.yml` 以前只绑定挂载三个子目录（`data/user`、`data/memory`、`data/knowledge_bases`）。其他目录都位于容器的可写层中，每次重建容器时都会丢失：`data/system`（JWT 签名密钥、账号、授权记录、审计日志、按所有者保存的 Codex 令牌）、`data/users`（各用户的工作区）、`data/partners`、`data/cli-apps`。现在它会挂载整个目录树，与 `docker-compose.yml` 和 `compose.yaml` 一致。

**升级后首次执行 `up -d` 前**，请把这些状态数据从正在运行的容器中复制出来。否则，宿主机上的空目录会遮蔽这些数据，DeepTutor 会重新生成认证密钥（导致所有人退出登录），并在没有任何非管理员账号的情况下启动：

```bash
for tree in system users partners cli-apps; do
  docker cp "deeptutor:/app/data/$tree" "./data/$tree" 2>/dev/null || true
done
```

使用命名卷（`-v deeptutor-data:/app/data`）或源码构建 Compose 文件的部署不受影响，因为它们一直持久化整个目录树。

### 远程部署与反向代理

对于常见的**单容器**部署（即此镜像），完全**无需**配置 API 基础地址。浏览器向提供界面的源（如 `https://deeptutor.example.com`）发送相对路径 `/api/*` 和 `/ws/*` 请求，容器内的 Next.js 中间件再将它们转发到 `localhost:8001` 上的后端。只要将反向代理或 TLS 终止器指向已发布的 `:3782` 即可。

只有后端运行在独立容器中的**拆分部署**才需要设置 API 基础地址。编辑宿主机上的 `data/user/settings/system.json`（位于 `deeptutor-data` 卷内，可用 `docker volume inspect deeptutor-data` 找到其挂载点），将其设为前端容器访问后端容器使用的内部网络地址：

```json
{
  "next_public_api_base": "http://backend:8001"
}
```

如果 `system.json` 无法作为设置文档读取，例如有多余的尾随逗号、文件被截断，或者顶层值不是 JSON 对象，磁盘上的文件会原样保留，当前进程会使用默认值。警告会注明文件名和解析错误，并写入进程输出（因此可在 `docker logs` 中看到）；每个工作进程最多每分钟也会向后端日志写入一次该警告。修复 JSON 后，改动才会生效。加载器从不会改写无法读取的文档，因此你写入的设置仍在，可以修复。通过界面保存设置则会写入该文档，所以请先修复文件，再保存设置。

入口脚本每次启动时都会读取上述设置，并为 `proxy.ts` 导出 `DEEPTUTOR_API_BASE_URL`（优先级依次为 `next_public_api_base`、`next_public_api_base_external`、`http://localhost:8001`）。由于代理在**服务端**运行，`DEEPTUTOR_API_BASE_URL` 是前端*服务器*访问后端的地址，浏览器不会看到该 URL。`public_api_base` 可作为兼容别名使用，保存时会规范化为 `next_public_api_base_external`。

CORS 使用的是前端**源**，而不是 API URL。关闭认证时，DeepTutor 默认允许常规 HTTP/HTTPS 浏览器源。开启认证时，请添加确切的前端源：

```json
{
  "cors_origins": ["https://deeptutor.example.com"]
}
```

### 账号存储文件无法读取（`users.json`）

无法把 `data/system/auth/users.json` 读作 JSON 对象时，应用不会改写它。无论是多余的尾随逗号、文件被截断、文件不可读，还是顶层为非空数组，原始字节都会原样保留。在修复文件前，注册和管理员账号创建操作会返回 503，日志则会记录完整路径和原因。由于该文件保存着账号密码哈希的唯一副本，恢复需由运维人员处理：修复 JSON 或从备份恢复文件，应用不会替换它。存储文件不存在、为空、仅含空白字符、仅含字节序标记、内容为 `null`、`[]` 或 JSON 标量时，则视为不含账号的新存储。

### 宿主机上的 LLM 服务提供商（Ollama / LM Studio / llama.cpp / vLLM / Lemonade）

在 Docker 内部，`localhost` 指的是容器自身，而不是宿主机。要访问宿主机上运行的模型服务，推荐使用宿主机网关：

```bash
docker run --rm --name deeptutor \
  -p 127.0.0.1:3782:3782 -p 127.0.0.1:8001:8001 \
  --add-host=host.docker.internal:host-gateway \
  -v deeptutor-data:/app/data \
  ghcr.io/hkuds/deeptutor:latest
```

然后在 **Settings → Models** 中，将提供商的 Base URL 指向 `host.docker.internal`：

- Ollama LLM：`http://host.docker.internal:11434/v1`
- Ollama 嵌入服务：`http://host.docker.internal:11434/api/embed`
- LM Studio：`http://host.docker.internal:1234/v1`
- llama.cpp：`http://host.docker.internal:8080/v1`
- Lemonade：`http://host.docker.internal:13305/api/v1`

Docker Desktop（macOS/Windows）通常无需 `--add-host` 即可解析 `host.docker.internal`。在 Linux 上，使用该参数是更通用的做法。

**Linux 上的另一种方式——使用宿主机网络：** 添加 `--network=host`，并删除 `-p` 参数。容器会直接共享宿主机的网络，因此可以打开 <http://127.0.0.1:3782>（或使用 `system.json` 中的 `frontend_port`），也可以用普通的 localhost URL 访问宿主机服务。

在宿主机网络模式下，进程直接绑定宿主机的网络接口（无法通过 `-p 127.0.0.1:` 限制绑定范围）。为了不把服务暴露给局域网，请设置 `BACKEND_HOST=127.0.0.1` 和 `FRONTEND_HOST=127.0.0.1`，分别覆盖 uvicorn 的 `--host` 和 Next.js 的 `HOSTNAME`（两者默认为 `0.0.0.0`）。请只在使用 `--network=host` 时设置这两个值：桥接模式下绑定到回环地址会使 `-p` 发布的端口无法转发。

---

## Podman / 无根模式 / 只读根文件系统

如果希望使用最严格的默认安全配置，也就是无根模式加只读根文件系统，可以从项目提供的 `compose.yaml` 开始。它拉取同一 `ghcr.io/hkuds/deeptutor:latest` 镜像，并依靠入口脚本的 chown、supervisord 对各程序的降权、`proxy.ts` 的 URL 转发，以及宿主机上的绑定挂载来运行。

```bash
cp .env.example .env       # then edit if needed
podman compose -f compose.yaml up -d
podman compose -f compose.yaml ps
podman compose -f compose.yaml logs -f deeptutor
```

确认已启用无根模式（`podman info | grep -i rootless` 应返回 `true`）。

`compose.yaml` 的配置及其用意：

- **每个服务都设置 `read_only: true`。** 容器的根文件系统只读。仅各服务列出的 `tmpfs:` 挂载点，以及绑定挂载的 `./data` 和内容工作区目录可写。
- **`userns_mode: keep-id`。** 使用容器运行时的 keep-id 用户命名空间。请在目标宿主机上检查实际映射，不要假定容器中的 UID 0 或 UID 1000 对所有宿主机账号都有同样的映射。挂载选项 `:U` 会根据容器的映射调整所有权，可能更改宿主机目录的所有者。请使用专用数据目录，并验证写入权限。
- **对运行时需要写入的系统目录使用 `tmpfs:` 挂载。** 包括 `/tmp`（Python/Node 临时目录）、`/run` 和 `/var/run`（PID 文件），以及 `/var/log`、`/root`、`/home`。预设容量特意留得较大，可按需缩减。
- **不使用命名卷。** Podman 自动创建命名卷时，会将其归给用户命名空间映射后的 root（UID 100000）。若权限为 755 且所有者不匹配，首次写入 JSON 就会触发 `PermissionError`。绑定挂载自己拥有的宿主机目录可避免此问题。
- **端口只绑定到回环地址。** 每条 `ports:` 配置都带有 `127.0.0.1:` 前缀。去掉该前缀则会在所有接口上暴露端口。
- **没有沙箱执行器边车。** `docker-compose.yml` 方式提供加固的边车服务，在权限最小化的容器内运行不受信任的模型生成代码。Podman 方式不包含该边车，主应用会回退到 `bwrap`（Linux，且镜像中已安装），或使用由 `system.json` 中的 `sandbox_allow_subprocess` 控制的受限子进程后端。

### 不使用 `compose.yaml` 运行

`compose.yaml` 只是一个起点，并非唯一方式。若要直接使用 `podman run`，同样要满足上述条件：

```bash
mkdir -p data/user/settings
# Create defaults only when no settings exist; preserve existing configuration.
if [ ! -f data/user/settings/system.json ]; then
  printf '{}\n' > data/user/settings/system.json
fi

podman run --rm -d --name deeptutor \
  -p 127.0.0.1:8001:8001 \
  -p 127.0.0.1:3782:3782 \
  -v $(pwd)/data:/app/data:U \
  --read-only \
  --tmpfs /tmp:size=512m,mode=1777 \
  --tmpfs /run:size=32m,mode=0755 \
  --tmpfs /var/run:size=8m,mode=0755 \
  --tmpfs /var/log:size=64m,mode=0755 \
  --tmpfs /root:size=16m,mode=0700 \
  --tmpfs /home:size=16m,mode=0755 \
  --userns=keep-id \
  ghcr.io/hkuds/deeptutor:latest
```

容器启动后，前后端始终以非 root 用户 `deeptutor`（UID 1000）的身份运行。`podman exec deeptutor ps -o user,pid,comm` 会显示 `uvicorn`/`node` 子进程归 `deeptutor` 所有。`supervisord` 自身（PID 1）使用容器运行时启动它时指定的 UID：有根 Docker/Podman 使用 root，无根 Podman 配合 `userns_mode: keep-id` 时使用宿主机用户。

### Supervisord PID 文件

`[supervisord]` 节**不含 `user=` 指令**，因此 supervisord 以 PID 1 的 UID 运行，不尝试降低自身权限；只有子程序通过各自的 `user=` 指令降权至 `deeptutor`。早期设计在此处固定 `user=root`，导致无根 keep-id 无法正常工作。在该模式下，PID 1 是非 root 的宿主机用户，并且没有 `CAP_SETUID`，因此 supervisord 拒绝降权，在启动时报 `Can't drop privilege as nonroot user` 并退出（参见 supervisord 的 `options.py`）。

PID 文件写入 **`/tmp/supervisord.pid`**。上述各运行配置均将 `/tmp` 设为 `mode=1777`（所有用户可写），因此无论 PID 1 是 root 还是宿主机用户的 UID，也无论 `/var/run` 归谁所有，都能写入该 PID 文件。早期构建将 PID 文件设在 root 所有的 `/var/run/supervisord.pid`。在无根 keep-id 模式下，非 root 的 PID 1 无法写入，每次启动都会记录一条不影响运行的 `CRIT could not write pidfile` 消息。移到 `/tmp` 后就不再依赖 `/var/run` 的所有者和权限模式。

---

<a name="runtime-configuration"></a>

## 运行时配置

几乎所有可调整的选项都位于数据目录树中的 `data/user/settings/`。容器入口脚本每次启动时都会取消设置一组相关环境变量（`BACKEND_PORT`、`FRONTEND_PORT`、`NEXT_PUBLIC_API_BASE`、`NEXT_PUBLIC_API_BASE_EXTERNAL`、`AUTH_ENABLED`、`POCKETBASE_URL` 等），然后从 JSON 文件中重新读取并导出这些值。因此，请修改 JSON 文件后重启，**不要**尝试通过 Compose 环境变量设置这些选项。

| 文件 | 用途 |
|:---|:---|
| `system.json` | 前后端端口、公共 API 基础地址、CORS、SSL 验证、附件目录、SSRF 策略 |
| `auth.json` | 可选的认证开关、用户名、密码哈希、令牌和 Cookie 设置 |
| `integrations.json` | 可选的 PocketBase 和边车集成设置 |
| `model_catalog.json` | LLM、嵌入和搜索服务提供商的配置档案、API 密钥及当前启用的模型 |
| `interface.json` | 界面语言、主题和侧栏偏好 |
| `main.yaml` | 运行行为的默认配置及路径注入 |
| `agents.yaml` | 能力和工具的温度及令牌设置 |

全新安装时最相关的两项设置：

- **`system.json` → `next_public_api_base`**（内部网络地址）和 **`next_public_api_base_external`**（云端或外部覆盖值）。入口脚本读取这些值后导出 `DEEPTUTOR_API_BASE_URL`，供 `web/proxy.ts` 使用。`public_api_base` 可作为兼容别名使用，保存时会规范化为 `next_public_api_base_external`。
- **`system.json` → `backend_port` / `frontend_port`**。这是 supervisor 在容器内绑定的端口。如有改动，请相应更新每个 `-p host:container` 映射的右侧（或 `compose.yaml` 读取的 `HOST_PORT_*` 环境变量）。
- **`model_catalog.json` → `services.llm.fallbacks`**。这是由 `{"profile_id": "...", "model_id": "..."}` 条目组成的可选有序列表，引用的配置档案必须已存在于同一模型目录。它适用于**每次 LLM 文本调用**，包括聊天和后台任务模型（编书、阅读测验、翻译、记忆维护和主题命名）。它**不**适用于图像或视频生成、语音合成或转录、搜索服务或嵌入模型。这些服务有各自的客户端，而且悄悄切换嵌入模型会使现有向量索引失效。

  当当前模型在**产生任何输出前**失败时（触发速率限制、超出配额、认证失败、5xx 或传输错误），该轮次会切换到下一个已声明的候选模型继续执行。出错的候选模型会进入冷却状态：连续失败时，冷却时间按 60 秒 → 5 分钟 → 15 分钟递增；触发速率限制时遵循 `Retry-After`；认证失败时则停用该模型，直到配置档案被编辑。冷却期结束后，下一次请求会重新从主模型开始。配置回退链后，每个候选模型只尝试一次，不再执行完整的数分钟重试流程。最多允许配置四个回退模型；重复条目及指向当前模型的条目会被移除。

  在 **Settings → Language models** 中编辑回退链（编辑器会列出已有配置档案）。在该页面应用服务提供商的配置时会保留回退链；系统不会自动创建回退链。

- **`system.json` → SSRF 策略**。同一策略（`deeptutor/services/net_policy.py`）覆盖三类出站防护对象：MCP 服务器 URL、`web_fetch` 和伙伴频道的媒体下载。

  - `network_synthetic_ranges`（默认 `[]`）列出本地 Fake-IP 代理为公有主机名合成的私有 CIDR。声明这些网段后，公共站点才能通过此类代理加载。例如 Clash/Mihomo 使用 `["198.18.0.0/15"]`，Loon 使用 `["fd27:712::/32"]`，Surge/sing-box 则按实际配置填写。仅声明范围内的*主机名解析结果*享有例外；直接使用 IP 地址的 URL，以及解析到回环、链路本地或云元数据地址的结果仍会被拒绝。同一主机名出现第二个私有地址解析结果时，仍无法通过检查。
  - 将 `ssrf_protection_enabled`（默认 `true`）设为 `false`，只会关闭 RFC1918/CGNAT/ULA 这一层防护，供确实需要访问局域网 MCP 服务器或内网页面的自托管部署使用。解析到回环、链路本地和元数据地址的结果仍会被拒绝，因此不能借此访问应用进程本身或云凭据端点。

  可以通过 `DEEPTUTOR_SSRF_SYNTHETIC_RANGES` 和 `DEEPTUTOR_SSRF_PROTECTION_ENABLED` 在部署时覆盖上述设置；PR #2857 引入的仅用于 MCP 的 `DEEPTUTOR_MCP_FAKE_IP_RANGES` 仍然有效。所有这些设置都在请求时读取，因此编辑后无需重启，下一次获取操作即可生效。

  这两种选项都需要主动启用，且只适用于**单用户**部署。关闭私有地址防护层后，**Settings → Network** 会显示红色警告，并说明实例是多人共享（已开启认证）还是任何人都可访问，因为放宽后的防护规则对每个调用方都生效。启动时也会在日志中记录同样的放宽情况。

应用有意忽略项目根目录下的 `.env` 文件，不将其作为应用配置。推荐通过 Web **Settings** 页面编辑这些 JSON/YAML 文件；页面侧栏提供各设置区的直达链接。

---

## PocketBase

PocketBase 是用于认证和存储的可选边车服务。要启用它，请在 `data/user/settings/integrations.json` 中将 `integrations.pocketbase_url` 设为 `http://pocketbase:8090`，并同时启动 `pocketbase` 和 `deeptutor` 主服务。此时主应用会在 PocketBase 中存储用户账号和会话，而不是回退到 SQLite 的单用户布局。

`compose.yaml` 中的 `pocketbase` 服务（以及 `docker-compose.yml` 中修正后的挂载）会把 `./data` 下的三个子目录分别绑定挂载到 `/pb_data`、`/pb_public` 和 `/pb_hooks`，与上游 `ghcr.io/muchobien/pocketbase:latest` 镜像的入口脚本一致，该脚本使用绝对路径。早期的 `docker-compose.yml` 示例挂载的是 `/pb/pb_data`，首次启动会报错 `mkdir /pb_data: read-only file system` 并崩溃；本次 PR 修复了该问题。

PocketBase 仍然只支持单用户集成。多用户部署请将 `integrations.pocketbase_url` 留空，除非已接入外部用户存储。

---

## 故障排查

**容器启动时出现 `CRIT could not write pidfile /var/run/supervisord.pid`。** 只有在 PID 文件移至 `/tmp/supervisord.pid`（`mode=1777`，始终可写）之前构建的镜像才有此提示；当前镜像不会输出这条消息。不管是否出现该消息，supervisord 管理的子进程都能启动；这条消息不影响运行。解决办法是拉取当前镜像，或在旧镜像中将 `/var/run` 的 tmpfs 设为 `mode=1777`。

**页面可加载，但设置显示“Backend unreachable”。** 界面通过容器内代理访问后端，而不经过宿主机端口。这几乎总是因为后端启动失败（在 `docker logs deeptutor` 中查找 `[program:backend]` 相关行），或拆分部署中的 `DEEPTUTOR_API_BASE_URL` 有误，**不是**因为缺少宿主机上的 `:8001` 映射（界面不需要该映射）。

**在运行 Podman 的宿主机上出现 `Cannot connect to the Docker daemon`。** 运行 `systemctl --user start podman.socket`（无根模式），或为 `docker-compose` CLI 设置 `DOCKER_HOST=unix:///run/user/$UID/podman/podman.sock`，使其使用 Podman 套接字。

**使用命名卷时，首次写入 JSON 报 `Permission denied`。** 这是用户命名空间映射 root 所导致的权限问题。改用自己拥有的宿主机目录做绑定挂载，或在挂载卷时使用 `:U`。

**Unraid 上出现 `Data directory is not writable` / `Knowledge base not initialized (llamaindex)`。** 应用以非 root 用户 `deeptutor` 的身份运行。请将 `PUID`/`PGID` 设为绑定挂载在宿主机上的所有者对应的 UID/GID（见 [Unraid / NAS 绑定挂载](#unraid--nas-bind-mounts-puid--pgid)）。不要以 root 身份运行容器来绕过此问题。

**新镜像出现 `sed -i` 错误。** 正常情况下不会出现：运行时已不再修改构建产物，URL 在请求时转发。如果仍看到此错误，很可能正在使用较旧的镜像，请重新拉取 `ghcr.io/hkuds/deeptutor:latest`。

**设置页面不接受 API 基础 URL。** 在宿主机上打开 `data/user/settings/system.json`，直接设置 `next_public_api_base_external`。界面绑定的是 `public_api_base`（旧版别名），保存时旧字段会按规范转换。

---

## 安全说明

- 启动 `supervisord` 前，镜像会降低权限，切换为非 root 用户 `deeptutor`（默认 UID 1000；有根 Docker 下可使用 `PUID`/`PGID`）。以 root 身份执行的只有入口脚本、尝试对 `/app/data` 执行的 chown，以及环境变量导出。应用进程自身不会继续以 root 身份运行。
- 使用 `read_only: true`，同时给预期可写的系统目录设置 `tmpfs:`，可使容器的根文件系统在运行时不可变。如果进程尝试写入列出的 tmpfs 路径和绑定挂载的 `./data` 目录树以外的位置，写入会失败。
- 在宿主机上使用 `userns_mode: keep-id`，意味着即使发生容器逃逸，获得的也只是当前宿主机用户的权限，而非 root 权限。
- 对于不受信任的模型生成代码，沙箱执行器边车（在 `docker-compose.yml` 中，**不在** `compose.yaml` 中）提供最强的隔离配置：即使发生沙箱逃逸，也只会进入一个精简的无特权容器，既接触不到应用密钥，也不会进入主应用。Podman 方式改用无根容器部署，主应用会回退到 `bwrap` 或由 `sandbox_allow_subprocess` 控制的受限子进程后端。
- 启用认证（`data/user/settings/auth.json` → `auth_enabled = true`）后，通过 `dt_token` Cookie 控制对 `/api/*` 和 `/ws/*` 的访问。`web/proxy.ts` 读取 `DEEPTUTOR_AUTH_ENABLED`（由入口脚本在每次启动时导出），据此决定是否要求该 Cookie。
- CORS 使用的是前端**源**，而不是 API URL。启用认证后，请在 `system.json` 中将 `cors_origins` 设为部署实际提供的确切前端源。
- 可通过 `system.json` 中的 `security_guard` 和 `guard` 可选依赖项（`DEEPTUTOR_EXTRAS: "guard"`）启用请求筛查功能，包括速率限制、IP 允许/拒绝列表和攻击模式扫描。该功能默认关闭，详见 [SECURITY_GUARD.md](SECURITY_GUARD.md)。

## 实现与验证

- [Dockerfile](../Dockerfile)
- [docker-compose.yml](../docker-compose.yml)
- [docker-compose.ghcr.yml](../docker-compose.ghcr.yml)
- [compose.yaml](../compose.yaml)
- [scripts/docker_compose.py](../scripts/docker_compose.py)
- [tests/scripts/test_docker_compose.py](../tests/scripts/test_docker_compose.py)
