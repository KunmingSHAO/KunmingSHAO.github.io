---
title: "FlagRot: Selective Rotation for Low-Bit KV Caches"
short: "FlagRot"
collection: publications
selected: 0
area: 'LLM systems'
pub_type: preprint
permalink: /publication/FlagRot_26
excerpt: 'FlagRot chooses where to apply a Hadamard rotation before quantizing cached keys.'
blurb: 'FlagRot estimates how much quantization will distort attention scores and uses that estimate to choose a rotation for each 32-channel group of a key. At 2.5 bits per value, it reduces mean KL divergence across 12 models from 0.0187 to 0.0124 compared with KIVI.'
date: 2026-11-02 21:31:33 +0000
venue: 'arXiv'
venue_short: 'arXiv 2026'
venue_full: 'arXiv preprint'
authors: 'Kunming Shao, Xijie Huang, Jierun Chen, Jiaqi Shao, Yanli Wang, Jiangnan Yu, Qiwei Li, Wei Zhang, Kwang-Ting Cheng, Chi Ying Tsui'
role: first
arxiv: 'https://arxiv.org/abs/2611.03992'
code: 'https://github.com/KunmingSHAO/FlagRot_releaser'
thumb: 'FlagRot_26.svg'
citation: 'Kunming Shao, Xijie Huang, Jierun Chen, Jiaqi Shao, Yanli Wang, Jiangnan Yu, Qiwei Li, Wei Zhang, Kwang-Ting Cheng, and Chi Ying Tsui. FlagRot: Selective Rotation for Low-Bit KV Caches. arXiv preprint arXiv:2611.03992, 2026.'
---

A Hadamard rotation can spread a large key activation across several channels, making the group easier to quantize. In a group whose activations are already evenly distributed, the same rotation can introduce a peak. Both patterns occur within a single cached key.

FlagRot compares the original and rotated versions of each 32-channel group using a calibrated estimate of attention error. With per-channel quantization, it fixes the choices during calibration. With per-token quantization, it can choose again for each key and record the decision in the scale's sign bit. The vLLM plugin applies the corresponding rotation to the query when reading the cache.
