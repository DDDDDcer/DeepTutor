# 知识迁移指南

[手册](README.md) · [相关指南](INDEXING_RECOVERY.md)

本指南说明如何将 Obsidian、Hermes 或其他基于 Markdown 的工具中的现有笔记迁入当前的知识中心。
如果要在不同工作区之间迁移现有 DeepTutor 数据，请参阅[工作区数据迁移](workspaces.md)。

## 选择迁移方式

| 方式 | DeepTutor 保留的内容 | 适用场景 | 取舍 |
| --- | --- | --- | --- |
| 关联 Obsidian 仓库 | 指向原仓库的实时引用 | 继续以 Obsidian 中的原始笔记为准 | 仓库内容不会复制到向量索引中，因此不能作为 RAG 语料库 |
| 导入并建立知识库索引 | 将 Markdown 和其他受支持的文件复制到 `raw/`，再建立索引 | 使用选定的检索引擎搜索语料副本 | 原笔记之后的改动不会自动导入 |

DeepTutor 没有专用的 Hermes 一键导入工具。请将 Hermes 笔记导出为 Markdown，再按知识库导入流程操作。
先在笔记工具中检查导出结果；DeepTutor 不会转换专有格式。

## 准备源资料

1. 关联或导入之前，完整备份源仓库或导出内容。
2. 将笔记导出为 `.md` 或 `.markdown`。如果笔记工具提供相应选项，一并导出笔记链接到的图片和文档附件。
3. 如果应用导出的是 HTML 或其他格式，请在 DeepTutor 之外将其转换为 Markdown，抽查转换结果，
   确认链接和附件仍能正确打开。
4. 从上表选择一种方式，也可以同时采用两种：关联原 Obsidian 仓库处理日常笔记，需要检索时再导入副本建立索引。

## 关联 Obsidian

如果你仍主要用 Obsidian 编辑笔记，同时希望 DeepTutor 能浏览并补充同一批笔记，请采用此方式。

1. 在 DeepTutor 中打开**知识中心**，选择**创建知识库**，再选择**关联已有**和 **Obsidian**。
2. 输入 DeepTutor 服务端能访问的仓库目录的绝对路径，例如 `/Users/example/Documents/MyVault`。
   不要填写其他机器上的路径。
3. 为知识库取一个易于区分的名称，然后建立关联。
4. 在聊天中选中该知识库。此后，Obsidian 工具会对选中的仓库执行操作。

DeepTutor 只创建引用，不上传文件，也不建立索引。它能识别 Markdown 笔记、识别标签并循仓库内的链接导航，
同时忽略 `.obsidian`、`.trash` 和 `.git` 等内部目录。写入只做增补：可以新建笔记、追加内容或添加文档头部属性
（frontmatter），但助手不会删除或改写现有笔记正文。删除该知识库只会移除 DeepTutor 中的引用，不会改动原仓库。

如果是自行托管的容器，请挂载宿主机上的仓库，使同一路径在服务端容器内可见，再关联服务端能访问的路径。
只在宿主机上有效的路径不够。

若要对 Obsidian 笔记副本进行语义检索，请将副本导入为一个独立的索引型知识库。
保留已关联的仓库用于直接编辑，避免混淆两种用途。

## 导入 Markdown 或 Hermes 笔记

如果需要可检索的语料副本，请采用此方式。源笔记仍保留在原位置。

### Web

1. 将笔记和相关资源导出到本地文件夹，笔记使用 Markdown 格式。
2. 在 DeepTutor 中打开**知识中心**，选择**创建知识库**。
3. 选择**新建**并选定检索引擎。默认使用 LlamaIndex；只有在其他引擎的取舍更适合当前语料时才切换。
4. 上传文件、文件夹或 `.zip` 压缩包。
5. 等待解析和索引完成，确认几篇有代表性的笔记可以检索到，再考虑删除任何源备份。

**上传文件夹**会保留相对目录结构，将 `.zip` 压缩包添加到现有知识库也一样。解压时会执行安全检查：
跳过不受支持或不安全（`..`）的条目，并在上传结果中列出；隐藏条目和系统条目（`__MACOSX`、以点开头的文件、
`Thumbs.db`）会直接跳过，不另作提示。重复上传同一个压缩包是安全的：如果目标路径上已有内容完全相同的文件，
就跳过该文件；如果内容不同，就以 `name (2).ext` 的名称另存到同一目录，而不是覆盖现有文件。
压缩包上限为 200 MB。更大的导出包请先解压，再上传文件夹；此时大小限制按单个文件计算。

上传界面会列出受支持的扩展名和单文件大小限制。当前支持的 Markdown 扩展名为 `.md` 和 `.markdown`；
其他受支持的文本、文档、电子表格、演示文稿、EPUB、图片和源代码格式也按同一上传规则处理。

### CLI

从导出目录导入：

```bash
deeptutor kb create hermes-notes --docs-dir /path/to/hermes-export
```

导入单个文件或后续补充文件：

```bash
deeptutor kb create one-note --doc /path/to/note.md
deeptutor kb add hermes-notes --docs-dir /path/to/more-notes
```

CLI 会从 `--docs-dir` 递归收集受支持的文件，再将每个匹配的文件复制到知识库 `raw/` 目录的顶层。
同名文件可能覆盖先前复制的文件，因此遇到重名或需要保留目录层级时，优先使用 Web 界面上传文件夹。
使用 `deeptutor kb list` 和 `deeptutor kb info hermes-notes` 确认知识库已创建，并核对文档数量。

## 验证迁移结果

- 打开几篇样例笔记，分别选取一篇较短的、一篇中等长度的和一篇位于较深目录中的笔记，
  确认文本、链接和资源引用仍然可读可用。
- 对于已建索引的知识库，用准确的笔记名称、短语或概念进行有代表性的检索，确认引用来源指向预期笔记。
- 对于 Obsidian，搜索一篇笔记，打开一个链接或反向链接，再创建一篇临时笔记，最后在 Obsidian 中删除它。
- 在确认检索质量及资源引用无误之前，请保留原始备份。

## 实现与验证

- [deeptutor/capabilities/obsidian/vault.py](../deeptutor/capabilities/obsidian/vault.py)
- [deeptutor/api/routers/knowledge.py](../deeptutor/api/routers/knowledge.py)
- [deeptutor_cli/kb.py](../deeptutor_cli/kb.py)
