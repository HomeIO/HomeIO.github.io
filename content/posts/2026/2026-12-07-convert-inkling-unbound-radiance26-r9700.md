---
title: 'Convert your own Inkling model for Radiance 2.6 on an R9700'
date: 2026-12-07
topics: ['ai', 'engineering']
tags: ['llm', 'self-hosting', 'amd', 'radiance', 'quantization', 'speculative-decoding']
description: 'Convert a supported Inkling fine-tune for Radiance 2.6 with DFlash2 and vision on an R9700. Two Inkling coding rounds and a separate matched Qwen runtime check, with their limits.'
finding: 'The experimental Unbound conversion passed 22/32 then 24/32 coding tasks. A separate Qwen runtime comparison shows why decode speed and task completion must be measured separately.'
---

If you own an AMD Radeon AI PRO R9700, you do not always need to wait for someone
else to publish your preferred model in Radiance's format. When the architecture
and its drafter are already supported, the converter and recipes are available.
The remaining work is choosing the right inputs, converting them, and checking
that the result actually works.

My example is **Inkling 2 Mini Unbound v3.1 on Radiance 2.6 with IQR-V4 weights,
DFlash2 speculative decoding and the vision tower**. I used coding agents to help
with the conversion and validation work. The inference engine, quantizers and
DFlash2 implementation come from their upstream authors.

Two full coding rounds are finished: **22/32 and 24/32 strict passes**.
This is still a small sample, not a reliable ranking or proof that requantization preserved
all of the model's quality. **We will keep updating this article**, retaining every
round rather than replacing the first result with the
best run.

<!--more-->

## What you can convert yourself—and what you cannot

Radiance's [converter documentation][tools] covers Hugging Face checkpoints and
GGUF inputs. A `.rad` container can include the weights, tokenizer, chat template,
vision tower and a compatible speculative drafter. You are not limited to the
prebuilt containers in a model table.

But a converter does not add an unsupported architecture. Nor can it turn an
arbitrary small model into a compatible DFlash2 drafter. Check the
[architecture list][architectures] and the recipe for your **exact model family**
first. Tensor layout, tokenizer and drafter geometry have to agree.

For this example the inputs are:

- [Inkling 2 Mini Unbound v3.1][unbound], not the original vanilla Inkling weights.
- The compatible [Inkling 2 Mini DFlash2 drafter][drafter].
- [Radiance 2.6.0][release] and its matching plugins and recipes.

Unbound is a modified model with different refusal behavior and the publisher's
Prime add-on. Converting the vanilla model and changing its display name would
not reproduce it. Check the model's license and intended use before serving it.

## 1. Keep a separate runtime and preserve your working model

This was not a drop-in executable upgrade. The [Radiance changelog][changelog]
explains that the newer Inkling path expects IQR-V4 and DFlash2; legacy
NVFP4/DSpark containers are refused. Version 2.6 also uses plugin ABI 48. Mixing an
old architecture plugin with the new core is not a conversion strategy.

On a Linux host with a supported AMD driver and ROCm toolchain, the upstream
source-build route is:

```sh
git clone --branch v2.6.0 --depth 1 \
  https://codeberg.org/StillDeadcode/radiance.git radiance-2.6.0
cd radiance-2.6.0
./build.sh
export RADIANCE_HOME="$PWD/build/radiance_home"
```

The [build instructions][release] list the prerequisites. Run the build and any
GPU checks when the card is free, not beside someone else's benchmark. Keep the
new tree and output files separate from the runtime and container you already
use. Do not replace your default until the candidate passes your own checks.

## 2. Download the actual checkpoint and matching drafter

Here is the upstream download helper, with example local directories. Set these
paths to storage with room for the inputs, the new output and temporary files:

```sh
SOURCE=/srv/models/Inkling-2-Mini-Unbound-v3.1
DRAFTER=/srv/models/Inkling-2-Mini-DFlash2
OUT=/srv/models/inkling-unbound-radiance26

mkdir -p "$OUT"
scripts/hfget.sh nokeepai/Inkling-2-Mini-Unbound "$SOURCE"
scripts/hfget.sh incoai/Inkling-2-Mini-DFlash2 "$DRAFTER"
```

These download commands follow the repositories' current versions. For a
repeatable comparison, use fixed Hugging Face snapshots and record their commit
IDs and file hashes. Do not assume a moving `main` branch will still contain the
same weights when you repeat the experiment.

Prefer the best-quality source available. Our verified Unbound source was already
quantized; we did not have a verified BF16 Unbound checkpoint for this conversion.
**Requantizing it is lossy.** Dequantizing first does not recover the precision
that the source already lost.

## 3. Choose calibration or an explicitly experimental quick conversion

Start with the upstream [Inkling IQR-V4 recipe][recipe]. It specifies the supported
expert encoding, attention projections, embedding, output head and drafter.
Do not apply one generic four-bit rule to every tensor. In this recipe, for
example, the drafter's down projections use int8 while other drafter linears use
four-bit trellis weights; some components stay BF16.

The calibrated route records activation statistics and supplies them through
`CALIB`, as described in the recipe. That is the route to investigate when you
want a measured low-bit fit, not just a container that loads. Its documented BF16
calibration model is about 53 GB, so the complete calibration setup is **not a
single-R9700 recipe merely because the final model fits on one card**.

Our full calibration attempt did not finish within its time allowance. We did
not relabel the partial statistics as successful calibration. Instead, I approved
an isolated **uncalibrated quick trial** and kept it optional.

To make that choice explicit in the fresh-checkpoint route, copy the upstream
recipe and remove only the two expert rules' `calib=$CALIB` arguments:

```sh
{
  printf '# Experimental uncalibrated trial: no activation Hessians.\n'
  sed 's/ calib=\$CALIB//g' data/recipes/inkling2-mini-iq4r-v4.recipe
} > "$OUT/inkling2-mini-uncalibrated.recipe"
```

The expert rules still select the upstream trellis quantizer, but without the
recorded Hessians it takes its no-Gram fallback. This is **not equivalent to the
calibrated upstream release**. A recipe name containing IQR-V4 does not certify
accuracy. Keep a calibration-free candidate labelled experimental and compare it
with the source before trusting it.

## 4. Convert the text model, bundle DFlash2, then add vision

The public fresh-checkpoint workflow is documented in the upstream recipe:

```sh
build/bin/rad-convert "$SOURCE" \
  --recipe "$OUT/inkling2-mini-uncalibrated.recipe" \
  --draft-model "$DRAFTER" \
  --gpus 0 \
  --max-ctx 131072 \
  --kv-cache-dtype i8 \
  -o "$OUT/inkling-unbound-text.rad"

build/bin/rad-convert "$SOURCE" \
  --add-vision "$OUT/inkling-unbound-text.rad" \
  -o "$OUT/inkling-unbound-iqr-dflash2.rad"

build/bin/rad-info "$OUT/inkling-unbound-iqr-dflash2.rad"
build/bin/rad-info --meta "$OUT/inkling-unbound-iqr-dflash2.rad"
build/bin/rad-info --recipe "$OUT/inkling-unbound-iqr-dflash2.rad"
```

`--gpus 0` selects the converter's visible GPU index; identify your R9700 first if
you have several cards. The 131,072-token declaration follows our conversion's
bound. It is not proof that every workload at that length fits or remains good.

**Reproduction boundary:** these commands follow the upstream fresh-checkpoint
route. Our measured artifact used a reuse shortcut: we converted Unbound's text
weights, then appended the original Unbound vision tensors and the DFlash2 tensors
from an already-converted compatible donor. I have not run this exact combined
fresh-download route as a second end-to-end reproduction. It avoids our local
repacking helper; it should not be confused with the precise command history of
our benchmark artifact.

The text conversion we actually ran took **3,587 seconds**, roughly an hour. The
complete container was **15.51 GB** on disk, including vision and DFlash2. Neither
number is a promise about your conversion time or runtime memory use.

### If you reuse tensors, verify the boundaries

Our local assembly helper checked model geometry, the primary and auxiliary
vocabularies, metadata, tensor descriptions and payload checksums. It copied
vision from Unbound and only drafter tensors from the compatible donor—not the
donor's vanilla text experts.

Two details mattered: the RAD header's auxiliary-vocabulary layout differed
between SDK versions, and append finalization could invalidate a previously
mapped header view. The verifier needed small owned descriptor and metadata
snapshots before finalization, not a copy of the whole model. A file that was
successfully written still needed to be reopened and checked.

You do not need that local helper for the fresh-checkpoint commands above.
However, if you write a repacker to reuse existing containers, matching model
names is not a sufficient compatibility check. Preserve the originals and verify
what was retained and what was appended.

## 5. Start small and enable the actual drafter

Use a separate configuration and bind the test server to loopback. This is an
**8K, one-request smoke-test configuration**, not our full benchmark profile:

```yaml
server:
  host: 127.0.0.1
  port: 8000
  kernels: libr4d
models:
  inkling-unbound-local:
    model: /srv/models/inkling-unbound-radiance26/inkling-unbound-iqr-dflash2.rad
    tp: 1
    max-model-len: 8192
    max-num-seqs: 1
    flex:
      kv:
        min-tokens: 8192
        max-tokens: 8192
    kv-cache-dtype: i8
    placement: all_vram
    host-pool-mib: 0
    weights-disk-tier: false
    num-speculative-tokens: auto
    draft-window: adaptive
    reasoning-effort: high
    thinking-token-budget: 4096
    temp: 0.6
    top-k: 50
    top-p: 1.0
```

Save it as `inkling-unbound.yaml`, adjusting the model path if you changed `OUT`:

```sh
build/bin/radiance --config inkling-unbound.yaml --check
build/bin/radiance --config inkling-unbound.yaml
```

`libr4d` is the RDNA4 backend. `tp: 1` is one card. The small KV allocation is a
starting point for functional checks; increase context or concurrency only after
checking memory headroom. It is not a recommendation to copy another user's
maximum cache allocation.

Our full benchmark used 128K per request, two slots sharing 256K of int8 KV, with
all weights in VRAM and a 210 W R9700 power cap. **Full-length 128K input quality
was not tested.** I did not establish that int8 KV is the best cache format for
every workload; it is the recorded configuration for this experiment.

## 6. Check accepted drafts, not just a configuration label

With the server running, send a small request from another terminal:

```sh
curl --fail-with-body --no-buffer http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"inkling-unbound-local","messages":[{"role":"user","content":"What is 17 times 23?"}],"max_tokens":512,"stream":true,"stream_options":{"include_usage":true},"chat_template_kwargs":{"reasoning_effort":"high"}}' \
  | tee inkling-smoke.sse
```

Check the answer, then the native timing data. Our public arithmetic check returned
391 with **52 drafted and 38 accepted tokens**. During the two-task coding smoke,
DFlash2 proposed **5,382** tokens and the target accepted **3,076**. That is evidence
that speculative decoding was doing work, rather than merely being selectable in
a UI.

Read the stream through EOF: native timing and usage fields can arrive after the
answer text. Look for `draft_n` and `draft_n_accepted` in the backend timing data.
A loaded model, a positive token rate, or `num-speculative-tokens: auto` alone is
not proof of accepted speculation. Conversely, one short request with no accepted
drafts does not diagnose the whole deployment; inspect longer requests too.

The drafter's trained block size was eight. That is not a promise of eight
accepted tokens on each step. We used automatic selection and an adaptive window,
not a manual two-token limit. Also, Inkling is an always-thinking model here:
`high` is an explicit effort setting, not an on/off switch or a guarantee of the
same reasoning work as another model.

Then run code tasks with external checks. If you retained vision, check an actual
image request separately; the presence of its tensors is not image-quality proof.
Keep memory guards active. Passing startup is not permission to remove a guard
when a longer request trips it.

## What these tests establish

The reference was the preserved Unbound NVFP4/DSpark deployment, not vanilla
Inkling or a llama.cpp profile.

The initial matched two-task smoke passed on both the old reference and the new
candidate. The candidate had higher measured decode and prefill rates, but used
more output and reasoning tokens and took longer overall:

| Two-task smoke | Old reference | New conversion |
| --- | ---: | ---: |
| Passed tasks | 2/2 | 2/2 |
| Decode rate | 163.6 tok/s | 186.7 tok/s |
| Prefill rate | 3,036 tok/s | 3,903 tok/s |
| Completion tokens | 3,569 | 4,030 |
| Recorded reasoning tokens | 1,292 | 1,767 |
| Total solver time | 34.99 s | 40.24 s |

Those smoke rates are aggregate rates from that small check, not the medians below.
The increased token counts support a workload explanation for the extra waiting;
they do not isolate every source of the time difference.

The subsequent **one full 32-task round** of the new conversion recorded:

| Metric | First full round |
| --- | ---: |
| Strict passes | 22/32 (68.75%) |
| Code-correct outcomes | 22/32 |
| Model failures | 10 |
| Infrastructure errors | 0 |
| Total solver time, including failed attempts | 26.36 min |
| Median native decode rate across coding requests | 191.85 tok/s |
| Median native prefill rate across coding requests | 3,625.69 tok/s |
| Requests with native timing data | 314/314 |

A strict pass requires both the external code checks and the operational rules to
pass. Completing 32 attempts does **not** mean delivering 32 working fixes. The
solver total includes the agent's tool work and failed attempts, but excludes
model loading, separate final grading and editorial work. It is not a measured
human end-to-end delivery time.

### Update: the second full round is finished

The repeat used the same artifact, task fingerprints, high effort, 4,096-token
thinking budget, sampling, cache, DFlash2 settings, power cap and deadlines.
It did not selectively retry failures or replace the original results.

| Metric | First round | Second round |
| --- | ---: | ---: |
| Strict passes | 22/32 (68.75%) | 24/32 (75%) |
| Code-correct outcomes | 22/32 | 24/32 |
| Model failures | 10 | 8 |
| Infrastructure errors | 0 | 0 |
| Total solver time, including failed attempts | 26.36 min | 31.48 min |
| Requests | 314 | 372 |
| Median native decode rate | 191.85 tok/s | 190.87 tok/s |
| Median native prefill rate | 3,625.69 tok/s | 3,587.86 tok/s |
| Requests with native timing data | 314/314 | 371/372 |

Two tasks changed from a strict failure to a pass: pizza-match explanations and
quiz dealbreaker counts. None of the first round's strict passes was lost.
The repeat bought two additional passes with about **19% more solver time**.
Native decode rates were nearly unchanged, while the number of requests grew.
That is another reason to report completed work and correctness alongside tok/s.


Two rounds are still a small sample. They support treating this conversion as a
working candidate, not claiming quality equivalence or a universal speedup.

There was no matched 32-task old-Unbound reference round in this experiment, so
the full-round table does not establish a Radiance 2.6 speedup over the old
Unbound deployment. It also does not isolate the effect of DFlash2, quantization
or the runtime upgrade. The checkpoint's behavior, reasoning, sampling and failed
trajectories all matter.

For an R9700 owner, the useful initial finding is narrower: **a converted,
optional Unbound candidate ran real coding tasks with verified DFlash2 activity**.
You can investigate a supported fine-tune without waiting for a ready-made
container. You still need to validate the result; file format compatibility is
not quality preservation.

### Update: a separate Qwen runtime comparison

We also finished a **separate Qwen4 35B-A3B Uncensored comparison** on the R9700:
Radiance 2.4.1 with PR801 against Radiance 2.6. Both used the same Qwen weights,
210 W cap, sampling, context and cache settings, explicit `high` reasoning,
65,536-token output limit and 200-request budget. Per-task deadlines were unchanged.
Both used a fixed two-token MTP window—not Inkling's DFlash2.

**One complete 32-task round per runtime, recorded on 7 December 2026:**

| Metric, same 32 tasks | Radiance 2.4.1 + PR801 | Radiance 2.6 |
| --- | ---: | ---: |
| Strict passes | 19/32 | 22/32 |
| Code-correct outcomes | 22/32 | 23/32 |
| Model failures | 13 | 10 |
| Infrastructure errors | 0 | 0 |
| Total solver time, including failed attempts | 85.09 min | 57.92 min |
| Requests | 441 | 334 |
| Median native decode rate across coding requests | 209.33 tok/s | 215.56 tok/s |
| Median native prefill rate across coding requests | 8,602.78 tok/s | 8,551.16 tok/s |
| Requests with native timing data | 440/441 | 334/334 |

In this pair of rounds, 2.6 recorded **three more strict passes and about 32% less
solver time**. The coding-request decode median was only about 3% higher.
These are different generated conversations, not identical requests. The task-time
difference is not a measurement of a 32% engine throughput improvement.

A separate fixed-input probe used the same 19,941-token prompt, 512-token output
limit, seed 4100 and high effort, excluding model loading. Decode measured
226.84 versus 239.91 tok/s, about **5.8% higher** on 2.6. Prefill measured
8,878.38 versus 8,589.49 tok/s, about **3.3% lower**. That is one probe per version,
not the coding benchmark's result.

The early task totals even reversed their ranking. On the first 16 tasks, 2.6
took **19.8% more solver time** and generated **57.5% more reasoning tokens**
(68,696 versus 108,180), despite a 3.5% higher native decode median.
After task 17, the time total favored 2.6 partly because the same failed drainage
problem consumed 7.8 minutes instead of 15.9. **Less time spent failing is not
a faster working fix.**

That is why I keep correctness, failed attempts, generated work and the full task
set beside tok/s. The completed round favors 2.6 here, but one round per version
does not establish a reliable ranking or prove that a runtime systematically
produces more or less reasoning.

This Qwen result does **not** validate the Inkling conversion, isolate DFlash2's
contribution or test the looped Qwen addon. It is a separate runtime check, not a
replacement for either Unbound round above.

## What we will repeat and update

We have repeated the same full task set once. Further updates will retain every
round, pass count, failure difference and timing range—not just the best
result. A fresh end-to-end reproduction of the public conversion route is also
needed before treating those commands as locally reproduced instructions.

The repeat record should include source and drafter revisions, runtime and plugin
versions, recipe, explicit reasoning budget, sampling, cache, context and power
policy. Changing calibration or quantization creates a new candidate, not a
silent replacement for this first result.

This article is about preparing and validating your own Radiance model. The
looped Qwen addon and its separate tradeoffs belong in a later article.

<!-- Evidence updated: 2026-12-07, two completed 32-task rounds for the same Unbound candidate.
Model: inkling-2-mini-unbound-v3-radiance26-iq4r-v4-dflash2.
Campaign: llm-optim-sweep/campaigns/20261207-unbound26-high-priority-resume-1round/.
Repeat: llm-optim-sweep/campaigns/20261207-unbound26-high-repeat2-1round/.
First-round-reference.json pins the original manifest, 32 outcomes and 32 receipts.
Repeat: 24 strict/code passes, 8 model failures, 0 infra, 1888.9838815431576 solver seconds,
372 requests, 371 native timing frames; all 32 editorial receipts present.
Sources: operator-handoff.json; serving-snapshot.json; campaign.json;
attempts/r1-inkling-2-mini-unbound-v3-radiance26-iq4r-v4-dflash2-*/outcome.json,
trial/requests.json and blog-updated.json.
Upstream conversion source: v2.6.0 commit63965a4e2c146b131a54d2e28e8e4b3ab8fabc86.
Local conversion receipt: quick-full-20261206-213816.json; exact assembly receipt
inkling26-unbound-iq4r-v4-dflash2.rad.append.json; llm-studio KB27226.
Full-round findings KB27239. Old reference in the two-task smoke is the preserved
Unbound NVFP4/DSpark deployment, not vanilla Inkling or a Qwen control.
Fresh HF + --draft-model + --add-vision command sequence is upstream-documented,
not a second locally completed conversion. Keep this distinction on later updates.
Separate runtime comparison: llm-optim-sweep/campaigns/20261207-qwen4-version-reasoning/matched-high/.
The Qwen comparison completed all 32 tasks per runtime, with 64 graded outcomes
and 64 publication receipts. The first-16 reasoning-token comparison uses
complete 145/145 and 138/138 native records.
This new article is separate from the live benchmark editor's publication target.
-->

[release]: https://codeberg.org/StillDeadcode/radiance/src/tag/v2.6.0/
[changelog]: https://radiance.stilldeadco.de/changelog/
[tools]: https://codeberg.org/StillDeadcode/radiance/src/tag/v2.6.0/docs/TOOLS.md
[architectures]: https://codeberg.org/StillDeadcode/radiance/src/tag/v2.6.0/docs/ARCHITECTURES.md
[recipe]: https://codeberg.org/StillDeadcode/radiance/src/tag/v2.6.0/data/recipes/inkling2-mini-iq4r-v4.recipe
[unbound]: https://github.com/nokeepai/inkling-2-mini-unbound
[drafter]: https://huggingface.co/incoai/Inkling-2-Mini-DFlash2
