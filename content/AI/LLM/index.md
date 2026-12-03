---
title: 大语言模型
description: 汇集大语言模型的架构、训练、推理、评测与应用笔记。
tags:
  - LLM
  - AI
  - 大语言模型
  - 深度学习
  - NLP
  - 预训练模型
---

## 分词与输入表示

- [[tokenizer-is-not-encryption|Tokenizer 是一种加密吗？]]
- [[DL/Embeddings/index|词向量与表示学习：SGNS、GloVe 与 fastText 的基础及边界]]

## 模型架构

- [[transformer-positional-encoding|Transformer 位置编码：绝对位置、相对偏置与 RoPE]]
- [[qwen3-8-flash-next-n-gram-embedding|Qwen3.8-Flash-Next 采用的 N-gram Embedding 是什么？]]

## 推理与结构化决策

- [[jev-shared-state-parallel-decisions|Jev 的并行推理：同一份数据问多题，换成多份数据会怎样？]]

## 机械可解释性

- [[scaling-monosemanticity-sparse-autoencoders|Scaling Monosemanticity 如何用稀疏自编码器拆解大模型特征]]

## 全模态交互智能体

- [[AI/Vision/index|视觉模型专题：从图像编码到多模态系统]]
- [[AI/Vision/vision-towers-and-connectors|视觉塔与连接器：图像怎样进入语言模型]]
- [[gander-omni-interaction-agent|Gander 怎样让全模态智能体边说边执行任务]]

## 执行框架与自我改进

- [[harness2-recursive-agent-harnessing-and-rsi|Harness² 深度解读及其与 RSI 的关系]]

## 目录边界

本目录保存大语言模型的架构、训练、推理、评测和通用智能体系统知识。通用神经网络基础仍放在深度学习目录，具体 GeoAI 模型与领域智能体放在对应应用主题下。
