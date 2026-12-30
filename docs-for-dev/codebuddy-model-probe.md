# CodeBuddy 模型可用性探测

`~/.codebuddy/local_storage/` 中缓存的 CodeBuddy 产品配置是**产品**目录。它列出的是产品已知的模型，而不是当前登录账号可以调用的模型。选择未向该账号开放的模型时，请求会失败并返回 `11102 service info not found`。

`deeptutor/services/llm/provider_core/codebuddy_model_probe.py` 会先过滤该列表，再将其提供给设置页的模型下拉菜单：

1. `fetch_codebuddy_models()` 仍按原有方式读取缓存的产品配置。
2. 使用共享的 CodeBuddy OAuth 会话，向每个候选模型发送一次最小化的流式补全请求（`max_tokens: 1`）。并发上限为 6，单次请求超时为 6 秒，总时限为 20 秒。
3. 只返回成功响应的模型。`11102` 表示该账号无法调用相应模型，因此将其隐藏。`11150` 表示推理模型拒绝了未指定推理强度的请求，此时会携带 `reasoning_effort: "medium"` 重试一次，而不是直接隐藏该模型。
4. 结果按账号缓存 6 小时；在此期间再次同步不会发起网络请求。

## 失败处理策略

服务中断、令牌过期、触发限流或收到 5xx **不能**证明模型不可用。遇到这些情况，探测无法得出结论，调用方会保留原有目录，因此离线启动不会清空模型列表。如果所有探测都无法得出结论，`available_codebuddy_models()` 会返回 `None`，`fetch_codebuddy_models()` 则回退到未经筛选的缓存。

设置 `DEEPTUTOR_CODEBUDDY_PROBE_MODELS=0` 可禁用探测，恢复原有行为。此探测不需要 Agent SDK，也不需要启动 `codebuddy` CLI 子进程，而是使用项目已有的依赖 `httpx`。

## 实测结果

用 macOS 桌面版和一个教育版账号进行测试。缓存中有 43 个候选模型：27 个返回 `200`，15 个返回 `11102`，1 个返回 `11134`（暂时不可用）。设置接口只返回了这 27 个可用模型，没有任何返回 `11102` 的条目。首次冷启动增加约 5 秒，之后使用缓存启动没有额外耗时。

运行单元测试：

```bash
pytest tests/services/llm/test_codebuddy_model_probe.py -q
```
