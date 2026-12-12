# GPT‑6.3 Astra 的输出 token 与提示词迁移

2026-12-12 核查，仅参考 OpenAI 官方资料。以 GPT‑6.2 Astra 为基线，讨论 API 调用，未做模型实测。

**最大输出和标准单价均未变化。** [发布说明](https://openai.com/index/introducing-gpt-6-3-astra/)中的 25% 指 API 标准和快速模式的服务速度提升。所查资料未给出相对 6.2 Astra 的通用输出 token 降幅，也未承诺同一提示下的可见回复一定更短。

| API 指标 | [GPT‑6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra) | [GPT‑6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) |
| --- | ---: | ---: |
| 最大输出 token | 128,000 | 128,000 |
| 最大输入 token | 922,000 | 922,000 |
| 上下文窗口（token） | 1,050,000 | 1,050,000 |
| 标准短上下文每百万输出 token（美元） | 40 | 40 |

## 回答长度和实际消耗怎么区分

- **只想让读者少读几行**，在提示中指定篇幅和必含信息。比如“用一行报告测试结果，失败时附首个失败用例名”。要比较读者看到的长度，单独统计最终正文的字数。
- **要控制 API 消耗**，看 Responses API 的 `usage.output_tokens` 总量和其中的 `usage.output_tokens_details.reasoning_tokens`。总量还可能包含未单列的格式 token，二者相减也无法精确还原正文字数或 token 数。多次请求完成一个任务时，按任务汇总。[官方计数说明](https://developers.openai.com/api/docs/guides/token-counting#understand-output-token-counts)
- **输出被截断**，检查 `status` 是否为 `incomplete` 且 `incomplete_details.reason` 为 `max_output_tokens`。这个预算覆盖推理、正文及不可见格式，设得太小可能在正文出现前就耗尽。[推理指南](https://developers.openai.com/api/docs/guides/reasoning)
- **长任务需要反复尝试**，6.3 新增的[持续推理](https://developers.openai.com/api/docs/guides/persistent-reasoning)可让模型在时限内尝试并验证多种方案，最长 24 小时。它与固定 `reasoning.effort` 互斥，可能增加 token 用量和成本。单独评估这项功能，避免把模式变化算成模型差异。

## 旧 prompt 怎么改

[官方迁移和提示指南](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra#prompting-best-practices)建议先沿用原提示。用同一组任务和生产环境的推理设置，每次只试删一条通用格式、编码风格或前端设计要求。保留调用方依赖的输出格式、项目约定和设计要求。若原来启用了 Pro 或 Ultrafast，先改用双方都支持的模式，6.3 不支持这两项。

下面是按官方建议改写的中文示例，可按场景选用。

| 场景 | 可直接使用的提示 |
| --- | --- |
| 自动修复与验收 | 用失败样例复现问题，修复后重跑并检查相关测试。方案失败时在授权范围内换方法。局部受阻就完成其余部分并说明阻塞原因。需要改交付目标时先确认。 |
| 结论受到质疑 | 对照证据重新检查。证据充分就解释依据，有疑点就继续核实，发现错误就指出具体错处并更正。 |
| 长任务进度 | 开始时简述计划。约每分钟在合适的节点报告关键发现或方向变化。等待期间没有变化就跳过。 |
| 对外写作 | 给受影响的客户写两句话，说明哪些功能受影响、何时会再次更新。内部排障记录仅供参考。 |

**建议的对比顺序**：先固定提示、工具和推理强度，只换模型。再固定 6.3，逐条精简提示。每轮同时记录验收通过率、截断次数、每项任务的输出与推理 token、最终正文字数。若用量下降但截断增加，先检查任务是否完整交付。
