---
title: Slower Where It Counts: Layer-Selective FlashAttention Under a Fixed Time Budget
created: 2026-12-29
updated: 2026-12-29
type: concept
pillar: capabilities
pm_score: 0.305
tags: ["research", "capabilities"]
sources: ["raw/papers/slower-where-it-counts-layer-selective-flashattention-under-a-fixed-time-budget.json"]
---

# Slower Where It Counts: Layer-Selective FlashAttention Under a Fixed Time Budget

## 中文摘要
暂无中文摘要

## PM 关注指标
- 🎯 PM Score: 0.305
- 🏷️ Pillar: capabilities
- 🔑 Keywords: token, training, attention, precision, gradient

## 作者
Chongyi Wang, Jiarui Zhu, Changyu Liu, Hao Zhou, Jianshan Yang

## 摘要
In bfloat16 training, FlashAttention processes more tokens per second than PyTorch's Math backend, but Math's gradients can align more closely with a full-precision (FP32) reference. Even when FlashAttention yields lower validation loss than Math in a fixed time, it need not be the best choice for e...

## 中文摘要
暂无中文摘要

## 链接
- 📄 arXiv: http://arxiv.org/abs/2612.44163v1

## PM 视角解读
> 由 Stage 2 LLM 分析后补充

## 相关
- 相关概念: TBD
