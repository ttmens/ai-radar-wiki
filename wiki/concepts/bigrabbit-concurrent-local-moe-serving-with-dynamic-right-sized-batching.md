---
title: BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching
created: 2026-12-16
updated: 2026-12-16
type: concept
pillar: patterns
pm_score: 0.305
tags: ["research", "patterns"]
sources: ["raw/papers/bigrabbit-concurrent-local-moe-serving-with-dynamic-right-sized-batching.json"]
---

# BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching

## 中文摘要
暂无中文摘要

## PM 关注指标
- 🎯 PM Score: 0.305
- 🏷️ Pillar: patterns
- 🔑 Keywords: agent, rag, memory, multi-agent

## 作者
Nengneng Yu, Peiqing Chen, Yuchen You, Sixian Xiong, Yibo Zhao

## 摘要
Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an ...

## 中文摘要
暂无中文摘要

## 链接
- 📄 arXiv: http://arxiv.org/abs/2612.22935v1

## PM 视角解读
> 由 Stage 2 LLM 分析后补充

## 相关
- 相关概念: TBD
