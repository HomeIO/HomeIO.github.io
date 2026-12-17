---
title: 'Radiance is my pick for Qwen4 on the AMD R9700'
date: 2026-12-17T00:00:00+01:00
draft: true
topics: ['ai', 'engineering']
tags: ['llm', 'self-hosting', 'amd', 'radiance', 'speculative-decoding']
description: 'Radiance 2.8 with adaptive MTP beat the Strata configurations I tested on a Radeon AI PRO R9700. A short throughput comparison, with its limits.'
finding: 'Radiance adaptive MTP decoded at 275/223 tokens per second at 4K/16K, versus 209/190 for Strata DFlash2 in this configuration comparison.'
---

[Radiance](https://codeberg.org/StillDeadcode/radiance) is my pick for Qwen4-35B-A3B on my 32 GB Radeon AI PRO R9700 under Linux. It was the fastest of the configurations I tested—not a universal winner across AMD cards, models or workloads.

Here are all five benchmark configurations, plus my current uncensored Qwen4 profile as a production reference. That profile also runs on Radiance. [Strata](https://github.com/Niko1221/Strata) was fastest with DFlash2, but did not catch Radiance in these samples.

All rates are **tokens per second**. Prefill processes the prompt; decode generates output tokens. On narrow screens, scroll the table sideways.

<div class="table-scroll" role="region" aria-label="Qwen4 throughput comparison" tabindex="0">

| Configuration | Decode 4K | Decode 16K | Prefill 4K | Prefill 16K |
| :-- | --: | --: | --: | --: |
| Radiance RTN + adaptive MTP | **275** | **223** | 9,165 | 8,739 |
| **Current uncensored + MTP** | **255** | **223** | **9,460** | **8,863** |
| Strata + DFlash2, window 6 | 209 | 190 | 5,682 | 5,464 |
| Strata + MTP | 153 | 169 | 3,751 | 4,688 |
| Radiance RTN, no speculation | 152 | 150 | 9,066 | 8,828 |
| Strata, no speculation | 75 | 75 | 5,836 | 5,616 |

</div>

## What I measured

All six received the same coding-oriented prompts: 3,993 and 15,994 tokens, high thinking, one active job and 256 generated tokens. No KV prefix-cache hits were counted, and warmup was excluded. Accepted draft tokens confirmed that MTP and DFlash2 worked; the controls made no speculative proposals.

I used Radiance **2.8.0** and Strata **0.2.33 / engine 0.1.83**, with its RDNA4 q4-lite component. DFlash2 used window 6 and confidence 0.35. Radiance 2.10.1 did not load the older RTN container, so its speed is not represented here.

This is a practical configuration comparison, **not an isolated engine benchmark**: Radiance RTN used `.RAD` weights; Strata used `UD-Q4_K_XL.GGUF`. The uncensored row is a different fine-tune using IQ4R-V4 weights, not a matched baseline. I took one sample per prompt length. These timings do not establish equal answer quality or coding-agent performance.

For this Qwen4 setup on the R9700, I am keeping Radiance.
