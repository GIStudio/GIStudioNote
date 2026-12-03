# Jev 的并行推理：来源与范围

核验日期：2026-12-03。交付为 `content/AI/LLM/jev-shared-state-parallel-decisions.md`，接入大语言模型索引。

| 正文内容 | 核对位置 |
| --- | --- |
| 一个共享状态、多道互不依赖的结构化题目 | TypeSafe [System One 接口](https://docs.typesafe.ai/api/system-one)的 Body、[State](https://docs.typesafe.ai/concepts/state)及[Parallel](https://docs.typesafe.ai/concepts/how-to-build-with-system-one#parallel)。JSON 数组是一个共享状态；文档允许用路径明确指向嵌套值。 |
| prefill 类比与实现边界 | TypeSafe [发布说明](https://typesafe.ai/blog/introducing-system-one-models-and-jev)的 Frontiers, Old and New 表及输出演示，只确认并行概率输出和不需要逐词生成；不据此推断内部前向次数、缓存共享或服务端合批。 |
| 1×M、N×1、N×M 的任务形状 | [Twitch cookbook](https://docs.typesafe.ai/cookbooks/twitch_chat_filter)说明如何做跨消息并发，并在每条消息上同时问三道题。独立文档的输入量算例是假设：逐题为 100×10×4040，合并为 100×4400；比值约 9.18。 |
| 官方单文档实验 | [Parallel questions](https://docs.typesafe.ai/cookbooks/parallel_questions)的 Setup、The only difference: cost and speed：`jev-1.14.0`，同一文档 13 题，两种组织方式各 5 轮。平均时长 0.24 秒对 2.81 秒是合并调用对串行延迟之和，不能外推到并发请求或不同模型。 |
| 生成模型对照 | vLLM 的[自动前缀缓存](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/)与[候选标签评分](https://docs.vllm.ai/en/v0.34.0/serving/online_serving/generative_scoring/)，分别用于比较共享输入和直接取分数。 |

验收 R1–R6：定义、示例、可追溯来源、基线边界、两种批处理及独立可读性见正文对应段落。未调用 Jev 在线接口或自行测量对比延迟；发布状态以对应 Pages 工作流和[正式页](https://notes.gistudio.xyz/ai/llm/jev-shared-state-parallel-decisions)为准。
