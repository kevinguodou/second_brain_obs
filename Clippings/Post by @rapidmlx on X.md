---
title: Post by @rapidmlx on X
source: https://x.com/rapidmlx/status/2128922602962104701
author:
published: 2026-12-05
created: 2026-12-05
description: We popped the hood on Qwen4-35B-A3B and found a wild local inference secret. It runs the exact same 3B-active backbone as Qwen3.6, yet out
tags:
  - clippings
---
We popped the hood on Qwen4-35B-A3B and found a wild local inference secret.

It runs the exact same 3B-active backbone as Qwen3.6, yet out of the box it is 3x slower locally and uses 11GB more RAM.

Why? To make a 3B-active model smarter without doubling compute, Qwen4 bet on three cloud-friendly tricks that currently tax local GPUs:

• 4-lane working memory: Hyper-Connections widen the internal highway 4x so layers stop overwriting each other. Smarter reasoning, fewer wasted tokens — great in cloud big batches, but 240 tiny toll booths per token at local batch=1.

• A 20B cheat sheet: A massive N-Gram table offloads rote memorization so the main layers focus on thinking. Practically free on cloud CPU RAM, but eats 11GB locally until offloaded to NVMe.

• Built for 1M context: QSA only attends to the most relevant tokens to fly on giant codebases. On short prompts, we pay its overhead before Qwen3.6’s fused kernels and MTP are ported over.

None of this is a fundamental speed limit. With fused kernels and NVMe offloading, Qwen4 has massive room to fly locally.

We’re already on it. 😎

![Image](https://pbs.twimg.com/media/HYtwO6abYAAFkwk?format=jpg&name=large)

---

## Comments

> **Sebastian Raschka @rasbt** · [2026-12-05](https://x.com/rasbt/status/2129219110278152546)
> 
> Regarding that n-gram trick, with an reasonably fast SSD, there is almost no penalty when offloading:
> 
> > **Sebastian Raschka @rasbt** · 2026-12-04
> > 
> > Follow-up number 2:
> > 
> > Note that most of that 12 GB the 20B n-gram table, and we could outsource it to the SSD without incurring a big token/sec penalty. I just tried that via the --lazy-mode on setting in llama.cpp.
> > 
> > ![Image](https://pbs.twimg.com/media/HYt4sa4WsAAjrcE?format=jpg&name=large)

> **a person on the planet earth @Tehdev42** · [2026-12-05](https://x.com/Tehdev42/status/2129183260525949342)
> 
> The real news here for low vram people is that the context requires 3-4 times LESS VRAM. In other words well optimized it will be faster than the 3.6 version because you can cache more experts in VRAM with same context (alternatively you can have more context same speed)

> **Andrej Szontagh @ScatteraAI** · [2026-12-05](https://x.com/ScatteraAI/status/2129115374486778361)
> 
> It's not as bad as it seems, for potato owners like me it's actually as good as 3.6 in terms of speed. The n-gram is streamed and experts are in RAM, having comparable speeds to 3.6 while being a lot smarter.

> **Tyler J. Dunn @dunnohten** · [2026-12-05](https://x.com/dunnohten/status/2129003860404420618)
> 
> is the extra 11gb the embedding table? trying to decide if the 35b is worth it on my 128gb mac

> **NeuralMyth | AI Agents, MCP & LLM @seoinetru** · [2026-12-05](https://x.com/seoinetru/status/2129043365035708719)
> 
> Strata (q4\_lite) have already been solved