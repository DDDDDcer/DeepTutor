# 科学研究工作流

[开发手册](README.md) · [相关指南](TOOLS_AND_CAPABILITIES.md)

DeepTutor 会在处理科研论文请求、启用论文搜索的对话和深度研究时挂载 `preprint`、`research_audit` 和 `research_lit`。这些工具按上下文启用，不属于[工具与能力](TOOLS_AND_CAPABILITIES.md#mounting-rules)中介绍的八个用户可开关工具。

- `preprint(paper, action="read", pages=[...])` 读取 arXiv 上的原始 PDF，保留请求中指定的版本和旧版归档 ID，记录文件的 SHA-256，并返回按页划分的文本和原始来源链接。下载上限为 32 MiB，PDF 最多 500 页；单次读取最多 20 页、36,000 字符。结果会明确标出读取覆盖范围，以及哪些地方没有可提取的文本。
- `preprint(..., action="figures")` 会选取可能含有图注的页面，除非调用方已指定页码。它忠实渲染原始页面，不声称能自动裁出单张图。对于支持视觉输入的模型，单次请求的上下文最多包含两张图像；像素数据不会写入持久化的工具元数据。链接标明来源版本和页码。页面已渲染不等于模型实际看过每张图像。
- `research_audit(paper, repository, ref="HEAD", files=[...], checks=[...])` 将 GitHub 修订引用解析为具体提交，并读取最多八个静态文件。引文核查要求论文引文和代码引文都能在获取的相应来源中找到。数值差异只是需要进一步核对含义的线索：仍须检查参数对应关系、单位、默认值和实际执行的路径。本地或管理员通过原生接口读取时，可以使用现有的 `GITHUB_TOKEN` 环境凭据；其他账户只能使用各自获授权的 MCP 连接，不借用部署用令牌。公共 API 的限流或访问错误仍应记为失败，相应内容仍未验证。该流程不会执行下载的仓库代码，也不会证明实验已复现。核查公式与方法时，请使用论文原文全文，并报告仍未验证的运行时、环境和数据检查项。
- `research_lit(topic, followups=[...])` 搜索 arXiv 原始元数据，允许指定最多三条后续查询，并按论文身份去重。其矩阵记录来源、作者、证据等级和覆盖范围。在判定研究结论一致或相悖之前，请阅读论文全文。深度研究的 APPEND 队列支持递归追查矛盾与证据缺口。

报告对照比较主张、方法、数据、指标、结果和局限，并引用论文页码与对应提交中的文件。作者的研究发现、模型的推断、生成的摘要和社区批注属于不同层次的证据，应当分别标明。检索不可用意味着失败，不能当作空结果或已验证的发现。

## alphaXiv 与自托管科研 MCP

目录包含官方的 [alphaXiv MCP 端点](https://www.alphaxiv.org/docs/mcp)，支持 OAuth 和四种科研阅读工具：论文发现、论文全文、按页查询和仓库文件读取。该预设不启用写入文献库的工具。需要一手证据时，请调用 `get_paper_content` 并传入 `fullText=true`；默认返回的中间报告属于生成式分析。

对话和深度研究对这些工具使用相同的账户、工作空间及伙伴授权视图。`preprint(action="mcp", mcp_tool="<qualified name>", arguments={...})` 可以调用服务端已声明且获授权的科研阅读操作。采用 Feynman 风格的自托管 MCP 服务可以通过这一绑定提供 audit/lit/arxiv/alphaxiv 操作，或提供只读的讨论与批注操作。

`preprint(action="discussion")` 读取 alphaXiv 的公开论文页面，并将批注覆盖范围标为未验证：不能把生成的概述当作论文原文，也不能把可能遗漏动态评论的结果说成完整的讨论导出。当前官方 MCP 文档并未列出专用的评论端点。如果已配置的服务提供 `get_comments`、`get_discussions`、`get_annotations` 或 `get_errata`，相应输出会明确标为社区批注；不可用的工具仍不可用。

## 受信任的私有 MCP 源

管理员可以在管理员 MCP 注册表中设置 `allow_private_network=true`，批准某个专用远程服务的源。编辑器提供此设置；管理员可以用一条禁用的记录授予许可，而不对外公布共享工具连接。仅当账户自有服务的协议、主机和端口与管理员当前批准的源完全一致时，才能为该服务启用同一选项。

```json
{
  "servers": {
    "research_origin_approval": {
      "url": "http://research.internal:8080/mcp",
      "allow_private_network": true,
      "enabled": false
    }
  }
}
```

此例外仅允许该源使用符合 RFC1918 的 Docker 或局域网地址。自助配置的回环地址、云元数据地址、链路本地地址以及其他私有源仍会被拦截。建立连接、发起请求和决定是否允许使用工具时，都会检查 DNS 与批准状态；撤销管理员批准后，连接池中的连接会在下一次调用时被拦截。自助配置仍不允许重定向；共享传输会在连接到重定向目标前进行检查。此设置既不影响 `web_fetch`，也不影响原生的论文和仓库下载。归管理员所有的旧版本地/stdio 配置保持原有行为。原生 arXiv 元数据请求在进程内控制调用频率；服务提供方返回的限流错误仍会显示。参见 [arXiv API 文档](https://info.arxiv.org/help/api/user-manual.html)。

## 实现与验证

- [deeptutor/tools/research_tools.py](../deeptutor/tools/research_tools.py)
- [deeptutor/services/research/primitives.py](../deeptutor/services/research/primitives.py)
- [tests/services/research/test_primitives.py](../tests/services/research/test_primitives.py)
- [tests/services/research/test_mcp_boundaries.py](../tests/services/research/test_mcp_boundaries.py)
