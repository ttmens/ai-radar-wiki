---
title: StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retri
created: 2026-12-23
updated: 2026-12-23
type: concept
pillar: capabilities
pm_score: 0.305
tags: ["research", "capabilities"]
sources: ["raw/papers/stridekv-accelerating-batched-long-context-decoding-via-periodic-reuse-of-retrie.json"]
---

# StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

## 中文摘要
暂无中文摘要

## PM 关注指标
- 🎯 PM Score: 0.305
- 🏷️ Pillar: capabilities
- 🔑 Keywords: inference, token, throughput, accuracy, recall

## 作者
Bin Xiao, Yuanhao Guo, Li Yuan, Yonghong Tian, Weihao Yu

## 摘要
Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retr...

## 中文摘要
暂无中文摘要

## 链接
- 📄 arXiv: http://arxiv.org/abs/2612.35527v1

## PM 视角解读
> 由 Stage 2 LLM 分析后补充

## 相关
- 相关概念: TBD
