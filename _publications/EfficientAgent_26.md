---
title: "EfficientAgent: What Makes KV Cache Offloading Work for Concurrent Agents?"
short: "EfficientAgent"
collection: publications
selected: 1
area: 'LLM systems'
pub_type: preprint
permalink: /publication/EfficientAgent_26
excerpt: 'Sizes and manages the host KV-cache tier by the reuse working set of a concurrent agent pool.'
blurb: 'Agent prefixes are reused only if the host tier holds the reusable context of the whole agent pool. EfficientAgent sizes the host KV tier by this reuse working set and gates writes when the tier is too small, cutting recomputed prompt tokens by 93% and end-to-end time by 39% on SWE-bench Verified coding agents.'
date: 2026-09-27 17:01:29 +0000
venue: 'arXiv'
venue_short: 'arXiv 2026'
venue_full: 'arXiv preprint'
authors: 'Kunming Shao, Jierun Chen, Jiangnan Yu, Xiao-Hui Li, Chaofan Tao, Yanli Wang, Huanxin Lin, Kwang-Ting Cheng, Chi Ying Tsui, Haoli Bai'
role: first
arxiv: 'https://arxiv.org/abs/2609.33762'
code: 'https://github.com/KunmingSHAO/efficientagent_release'
thumb: 'EfficientAgent_26.jpg'
citation: 'Kunming Shao, Jierun Chen, Jiangnan Yu, Xiao-Hui Li, Chaofan Tao, Yanli Wang, Huanxin Lin, Kwang-Ting Cheng, Chi Ying Tsui, and Haoli Bai. EfficientAgent: What Makes KV Cache Offloading Work for Concurrent Agents? arXiv preprint arXiv:2609.33762, 2026.'
---

LLM agents resend their whole conversation on every turn, and most of it was already processed on the previous turn. Serving systems avoid recomputing it by caching its key-value (KV) state and, when GPU memory runs out, by offloading that state to host memory. For agents, offloading gives inconsistent results: on the same coding-agent workload it speeds up one deployment, slows down another, and changes nothing on a third. The reason is that cached state must survive until it is used again: an agent's prefix is reused only if the host tier holds the reusable context of the whole agent pool, which we call the reuse working set.

EfficientAgent sizes and manages the host tier by this working set. A stack-distance model estimates the working set from agent histories to size the host tier, and a runtime policy stops writing large refills of evicted context when the tier is too small. On SWE-bench Verified coding agents, a host tier sized to the estimated working set cuts recomputed prompt tokens by 93% and end-to-end time by 39%.
