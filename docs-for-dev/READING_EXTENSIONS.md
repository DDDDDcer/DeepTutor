# 沉浸式阅读扩展

[开发手册](README.md) · [相关指南](PLUGINS.md)

沉浸式阅读通过 `deeptutor.reading_extensions` Python 入口点组发现服务端软件包。DeepTutor 在该组中内置了朗读、学习指导、词汇、测验和指定目标语言的翻译扩展；未安装任何扩展时，阅读器不会显示扩展工具栏。

入口点指向一个对象或类，必须提供通过校验的 `manifest` 以及 `run_action(action, context)` 方法。当前协议版本为 `1`。

```toml
[project.entry-points."deeptutor.reading_extensions"]
example = "example_reading_plugin:ExampleExtension"
```

```python
from deeptutor.reading.extensions import (
    ReadingAction,
    ReadingExtensionManifest,
    ReadingExtensionResult,
)


class ExampleExtension:
    manifest = ReadingExtensionManifest(
        id="example",
        version="1.0.0",
        name="Example",
        actions=[ReadingAction(id="explain", label="Explain")],
        result_types=["card"],
    )

    def run_action(self, action, context):
        return ReadingExtensionResult(
            type="card",
            title="Example",
            payload={"body": context.visible_text[:500]},
        )
```

## 安全边界

- 扩展路由受阅读 API 的全局身份验证策略保护。
- 材料、定位信息、已保存的来源锚点以及存储的单元文本均由服务端解析；浏览器不能用任意值替换它们。
- 仅在选中文本与已存储单元中的一段文字逐字一致时，才会将其转发给扩展。
- 扩展返回四种经过校验的结果类型之一：`card`、`quiz`、`feedback` 或 `browser_speech`。
- 结果序列化后不得超过 64 KB。测验和语音载荷还须通过额外的结构与长度校验。
- 单元超过协议规定的 60,000 字符上下文上限时，服务端会直接返回客户端错误，而不调用扩展。
- 操作的执行超时为 30 秒；超时后返回标准的可恢复「暂不可用」响应。已在线程中运行的同步 Python 处理函数无法安全终止，因此每个扩展有一个专用工作线程，超时后其熔断器保持断开；后续调用会立即失败，不会占用进程共享线程池或在其中排队。修复或移除卡住的扩展后，请重启 DeepTutor。
- 结果数据由 React 以纯文本渲染。扩展不能向阅读器发送 JavaScript 或原始 HTML。
- 发现和执行阶段的故障各自隔离。可选软件包发生故障时，不会妨碍打开文档或使用其他扩展。

协议在版本 `1` 内的变更必须保持向后兼容。未来若引入不兼容的接口约定，必须使用新的协议版本，而不是改变现有字段的含义。

## 实现与验证

- [deeptutor/reading/extensions.py](../deeptutor/reading/extensions.py)
