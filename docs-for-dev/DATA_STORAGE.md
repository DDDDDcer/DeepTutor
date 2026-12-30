# 本地数据持久化

[开发手册](README.md) · [工作区](workspaces.md) · [容器](CONTAINERIZATION.md)

DeepTutor 的默认安装不需要 PostgreSQL、MySQL 或其他数据库服务器。请备份运行时主目录下的 `data/`，以及存放在该目录之外的所有内容工作区。部分状态保存在 SQLite 中；设置、生成产物、知识库索引、缓存和导入的源文件仍以普通文件形式存放。

## 数据存放位置

运行时主目录是启动 DeepTutor 的目录。可设置 `DEEPTUTOR_HOME`，或使用 `deeptutor start --home` / `deeptutor init --home` 选择其他目录。在发布的容器镜像中，同样的目录树挂载在 `/app/data`。

默认管理员使用以下目录布局：

| 路径 | 内容 |
| --- | --- |
| `data/user/settings/` | JSON/YAML 格式的设置及提供方凭据 |
| `data/user/chat_history.db` | SQLite 中的会话、消息、轮次、题库条目和练习数据 |
| `data/user/.runtime/` | 私有运行时状态，例如 `workspaces.sqlite3` |
| `data/user/workspace/` | 默认内容工作区和生成产物 |
| `data/user/workspace/notebook/` | 以 JSON 文件存放的收藏集合及其索引（沿用旧目录名） |
| `data/user/workspace/co-writer/documents/doc_<id>/manifest.json` | 撰写的笔记页面、内容块、修订记录和页面元数据 |
| `data/user/logs/` | 应用日志 |
| `data/knowledge_bases/` | 知识库索引和按版本保存的来源数据 |
| `data/parse_cache/` | 共享文档解析缓存 |
| `data/users/<user-id>/` | 启用本地多用户身份验证时，各用户的工作区根目录 |
| `data/partners/<partner-id>/` | 为 Partner 创建的专用工作区 |
| `data/system/` | 账号、授权、审计记录、索引及所有者凭据 |

### 多用户模式下的工作区归属

单用户安装沿用现有的 `data/user/` 目录布局。启用本地账号后，首位管理员保留这个工作区。其他管理员和普通用户各自在 `data/users/<user-id>/` 下使用独立根目录，即使角色变更也不受影响。模型目录仍是部署级设置。

首次加载账号存储时，系统将所有者记录到 `data/system/auth/primary_workspace_owner.json`。对于已有部署，优先使用配置的引导账号，否则使用按注册顺序排列的第一条记录。如果升级前曾删除账号或调整账号顺序，请在启动新版本前根据手头的记录核对顺序。请一并备份账号存储和所有者标记。历史文件不会复制到其他管理员的私有工作区。撤销原管理员的管理员角色后，该用户会改用个人根目录；恢复其管理员角色后，即可重新访问历史根目录。删除原账号不会将历史根目录转给接替账号。

所选内容工作区可以位于 `data/user` 之外。此时，私有学习状态存放在 `<workspace>/.deeptutor/data/` 下，而账号设置、凭据、记忆和工作区登记信息仍保存在运行时主目录。可在**设置 → 工作区**查看每个账号的工作区路径。`deeptutor workspace show` 仅输出 CLI 当前工作区的路径。

收藏和撰写的笔记分别存储。旧版 SQLite 表 `notebook_entries` 存放题库条目，而不存放笔记内容块或收藏集合。如果选择外部工作区，这些基于文件的存储位于该工作区私有的 `.deeptutor/data/user/workspace/` 目录树下，仍使用 `notebook/` 和 `co-writer/documents/` 子目录。请备份完整的工作区（包括隐藏的 `.deeptutor` 文件），以保留学习记录以及笔记和收藏的内容。

## 数据库支持

本地存储后端支持 SQLite。不支持配置 PostgreSQL 或 MySQL 连接；设置 `DATABASE_URL` 或类似的环境变量不会改变 DeepTutor 的存储位置。

PocketBase 是可选集成，通过 `data/user/settings/integrations.json` 配置。它会将受支持的会话集合存入 PocketBase，但它不是 PostgreSQL 适配器，也不会将所有运行时状态迁入 PocketBase。设置、凭据、知识库索引、解析缓存、日志和工作区产物仍存放在运行时目录树中。目前 PocketBase 模式仅支持单用户；若要使用受支持的本地多用户 JSON/SQLite 布局，请将 `integrations.pocketbase_url` 留空。

## 检查和备份数据

DeepTutor 创建数据后，在运行时主目录中执行以下命令，列出私有运行时目录树中的 SQLite 数据库：

```bash
find data -type f \( -name '*.db' -o -name '*.sqlite3' \) -print
```

要检查 CLI 当前工作区，请运行以下命令。若要检查其他工作区，请将第一行替换为 `workspace="/path/to/workspace"`。

```bash
workspace="$(deeptutor workspace show | sed -n 's/^Path: //p')"
if [ -d "$workspace/.deeptutor/data" ]; then
  find "$workspace/.deeptutor/data" -type f \
    \( -name '*.db' -o -name '*.sqlite3' \) -print
fi
```

复制 `data` 或工作区之前，请停止 DeepTutor 和所有 Partner 进程。SQLite 可能有正在使用的预写日志文件；应用运行时只复制 `.db` 文件可能丢失近期事务。请备份运行时主目录下完整的 `data` 目录，以及每个单独配置的内容工作区。所有副本都应视为敏感数据，因为其中可能包含凭据、私密对话文本和上传的学习资料。

## 在不同部署之间迁移数据

以下步骤适用于在相同版本的部署之间迁移默认工作区。外部工作区的文件夹须单独复制，包括其中的 `.deeptutor/`。使用前，请在目标部署中检查其登记路径（见第 4 步）。

macOS 桌面应用的默认运行时主目录：`~/Library/Application Support/Open DeepTutor/workspace/data`。

1. **停止源实例和目标实例。** SQLite 预写日志文件会导致运行中实例的副本不可靠（见上一节）。

2. **复制整棵 `data/` 目录树**，包括 `data/user/.runtime/` 等隐藏目录以及所有顶层目录（`knowledge_bases/`、`memory/`、`partners/`、`system/` 等），而不只是 `user/`。从 Docker 命名卷导出时，可运行：

   ```bash
   mkdir export
   docker run --rm -v <volume>:/data -v "$PWD/export":/out alpine \
     sh -c "cp -a /data/. /out/"
   ```

   容器实际挂载的卷可能与你预期的不同，例如可能使用 Compose 创建的卷。导出前，请检查 `docker ps -a` 的输出并比较卷的大小。

3. **备份目标实例现有的 `data/`**，并将第 4 步列出的目标环境专用文件单独留存。删除目标实例中残留的 `chat_history.db-wal`、`chat_history.db-shm`、`usage.sqlite3-wal` 和 `usage.sqlite3-shm`，然后复制导出的目录树以覆盖目标目录，注意保留隐藏文件（例如 `rsync -a export/ "<target>/data/"`）。

4. **保留目标环境专用文件。** 复制完成后，放回目标实例原有的文件（也可以在复制时排除它们）：
   - `data/user/settings/system.json` 包含端口、CORS 和 SSL 选项，源环境中的配置可能不适合新环境。
   - `data/user/.runtime/workspaces.sqlite3` 使用绝对 `path` 登记每个工作区。容器中的登记库包含 `/app/data/...` 路径，这些路径在宿主机上不存在，因此桌面应用无法新建对话，并显示错误信息“The selected workspace folder does not exist.”。两个部署的默认工作区 ID 相同，目标实例原有的登记库仍会指向复制过去的 `data/user/workspaces/ws_*` 目录。

5. **启动目标实例**，确认可以访问会话和知识库、收到模型回复，并能开始新对话。

所有副本都应视为敏感数据，其中包含提供方凭据和私密对话文本。确认迁移成功后，请删除导出的副本。

已验证：使用两个默认工作区，从发布的容器（命名卷，镜像版本 1.7.4）迁移至 macOS（Apple 芯片）上的 Open DeepTutor 1.7.4 桌面应用。尚未验证：其他平台、跨版本迁移，或默认工作区之外另行登记的工作区（保留目标实例原有的登记库时，不会一并迁移这些工作区的登记项）。

## 实现与验证

- [deeptutor/runtime/home.py](../deeptutor/runtime/home.py)
- [deeptutor/services/path_service.py](../deeptutor/services/path_service.py)
- [deeptutor/services/workspace/context.py](../deeptutor/services/workspace/context.py)
