---
title: "PQ-HSA: Reusing Product-Quantized Scores for Hybrid Sparse-Approximate Attention"
short: "PQ-HSA"
collection: publications
selected: 2
area: 'LLM systems'
pub_type: preprint
permalink: /publication/PQHSA_26
excerpt: 'Reuses IVF-PQ retrieval scores so that unselected KV-cache tokens still enter the softmax as an approximate background term.'
blurb: 'Sparse attention usually gives unread tokens zero weight. PQ-HSA reuses the IVF-PQ scores computed for retrieval so the unselected tokens enter the same softmax as an approximate background. At 128K context and a 1-2% budget it beats Quest and SnapKV, and its decode attention runs 1.6x faster than FlashAttention-3 inside vLLM on an H20.'
date: 2026-09-27 16:47:14 +0000
venue: 'arXiv'
venue_short: 'arXiv 2026'
venue_full: 'arXiv preprint'
authors: 'Kunming Shao, Jierun Chen, Yanli Wang, Ruoyu Wang, Haoli Bai, Kwang-Ting Cheng, Chi Ying Tsui'
role: first
arxiv: 'https://arxiv.org/abs/2609.33746'
code: 'https://github.com/KunmingSHAO/pqhsa_release'
thumb: 'PQHSA_26.jpg'
citation: 'Kunming Shao, Jierun Chen, Yanli Wang, Ruoyu Wang, Haoli Bai, Kwang-Ting Cheng, and Chi Ying Tsui. PQ-HSA: Reusing Product-Quantized Scores for Hybrid Sparse-Approximate Attention. arXiv preprint arXiv:2609.33746, 2026.'
---

At each decoding step a language model attends over the key-value (KV) cache of every earlier token, so at long context the attention call is bounded by memory bandwidth. Sparse attention reads only a subset of keys chosen by a cheap score estimate, and most methods give the unread tokens zero weight, so accuracy drops at small budgets, most on tasks that aggregate information across the context.

PQ-HSA (hybrid sparse-approximate attention) builds an inverted-file product-quantization (IVF-PQ) index over the cached keys. It attends the selected tokens with their original keys and values, while the unselected tokens enter the same softmax through their PQ scores, summed per inverted list and multiplied by the list's mean value. At 128K and a 1-2% retrieval budget, PQ-HSA is more accurate than Quest and SnapKV on Llama-3.1-8B and Qwen3-30B-A3B and stays close to full attention; inside vLLM on one NVIDIA H20, the decode attention call runs 1.6x faster than the FlashAttention-3 kernel. A vLLM plugin runs PQ-HSA without changes to the engine source.
