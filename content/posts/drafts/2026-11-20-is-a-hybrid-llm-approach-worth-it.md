---
title: 'Is a hybrid LLM approach worth it? An honest attempt to answer it'
date: 2026-11-20
draft: true
topics: ['ai', 'engineering']
tags: ['llm', 'agents', 'ai-coding', 'benchmark', 'self-hosting', 'llama-cpp']
description: 'A completed Qwen/Ornith-to-Sol pilot: local-first saved frontier tokens, but no hybrid matched the full-sample pass count. Results, waiting-time trade-offs and a disputed grader.'
---

A local model does not need to solve the whole task to be useful. It might just
need to leave less work for a frontier model.

That sounds like a reasonable way to use a local GPU alongside a coding
subscription. Let the local model investigate and implement what it can, then
ask a stronger model to fix, finish and check the result. Spend fewer frontier
tokens without giving up the frontier model's help.

But there is an equally reasonable failure mode: the local model leaves a
plausible mess, and the frontier model spends more tokens understanding and
repairing it than it would have spent starting from scratch.

I ran an experiment to distinguish those cases. This is not another ranking of
local coding models. It is a comparison of **workflows**: how much frontier work
I save, how much longer I wait, and whether the final code still passes the
task's checks.

**The pilot is complete; this article remains a draft.** Local-first used fewer
frontier tokens overall, but no hybrid matched frontier-only's final pass count
on the full sample. One disputed task changes the conditional recommendation.

<!--more-->

## The question is a trade-off, not a pass rate

The local model that solves the most tasks by itself might not be the best
model to run before a frontier agent.

My two initial candidates represent different bets:

- **Qwen3.8 27B**, a dense model: perhaps waiting for a more complete local patch
  leaves the frontier model substantially less to do.
- **Ornith 1.5 35B-A3B**, a mixture-of-experts model: perhaps a faster first pass
  is enough. The frontier does more of the finishing, but I still use fewer
  frontier tokens than I would have used without local help.

I would accept a hybrid that saves fewer tokens than another hybrid if it
avoids a much longer wait. Conversely, I might accept more waiting for a task
that saves enough frontier work. There need not be one best configuration for
both situations.

The practical question is:

> Compared with frontier-only, how many frontier tokens can local-first save
> within the extra waiting time I am willing to tolerate, without lowering
> observed final correctness?

That last condition matters. A model that stops early with wrong code is cheap,
but it has not delivered an efficient solution.

## A separate experiment, using familiar tasks

The pilot takes **12 tasks from my 37-task historical coding suite**, drawn from
changes in projects I maintain. Every selected task had at least one observed
model failure among the models used to select the sample. Infrastructure
interruptions alone did not qualify a task.

This is deliberately a failure-enriched sample. It contains tricky behavior,
state transitions, numerical details and near-misses—not a representative
sample of everything a developer asks an agent to do. Its failure rate should
not be read as a failure rate for everyday coding work.

I reuse the task fixtures, not the old solver outcomes. The hybrid run has its
own frozen manifest, workspaces, checkpoints and reports. Its measurements are
not pooled with the existing local-only campaigns or V2 results.

### The five configurations

Each task runs with the frontier model alone and with each local model under
an announced **3-minute or 10-minute allowance**. Those are independent local
attempts from the original snapshot, not two checkpoints from one trajectory.

The local model is told its allowance in the prompt. It can finish early; the
runner enforces the cutoff if it does not. This tests a deadline-aware workflow,
not simply what happens when an otherwise identical agent gets another seven
minutes. The prompt can change its strategy, and local generation is stochastic.

Every frontier stage is repeated twice. For a hybrid, both repeats receive
separate copies of the **same saved local patch**. These repetitions measure
frontier variability conditional on that patch; they do not establish how
reliably the local model would produce it again.

| Scheduled work | Calculation | Sessions |
| --- | --- | ---: |
| Local attempts | 12 tasks × 2 local models × 2 allowances | 48 |
| Frontier reviews of local work | 48 patches × 2 independent reviews | 96 |
| Frontier-only baselines | 12 tasks × 2 independent runs | 24 |
| **Total** | | **168** |

That is 168 model sessions, not 168 independent coding problems. Each task's
frontier-only pair is shared as the baseline for all four hybrid configurations.

## What the frontier model actually receives

The frontier model is **`openai-codex/gpt-6.1-sol`**, running through OMP's native
Codex adapter at **high reasoning effort**. It is not a different model used as
a cost proxy, and I do not estimate its work from local-model pass rates.

For each hybrid handoff it gets:

- the original task prompt, without the local deadline addition;
- a fresh copy of the local workspace, with access to its diff against the
  original snapshot;
- the latest completed visible shell result, when available, labelled as
  evidence rather than a guarantee that the task is correct.

It does **not** get the local conversation, local model identity, reference
solution, hidden grader or hidden grade. Its instruction is to solve and verify
the task and leave correct work alone.

The frontier always runs, including after a locally passing patch. That makes
verification cost part of the experiment. It also lets me observe a frontier
agent breaking an already-correct result rather than assuming review is free
and harmless.

There is **no benchmark-imposed frontier deadline, request-count budget or
session-token budget**, in either the baseline or the hybrids. Real provider
limits and infrastructure-stall watchdogs still apply. When the frontier agent
submits, it is graded. A hidden failure is recorded, not fed back for another
repair attempt.

Uncapped time is an opportunity to finish correctly. It is not a guarantee that
the model will recognize when it is wrong.

### Hardware and isolation

Local inference uses one **Radeon AI PRO R9700 with 32 GB VRAM**, through
llama.cpp, llama-swap and a metered proxy, at the required **210 W power cap**.
The coding agents run on the Mac in disposable OS-isolated workspaces, with
read, bash, edit and write tools. They do not inherit my normal project context,
extensions or credentials. The real frontier credential stays in the parent
relay rather than the task workspace.

Qwen uses medium local reasoning effort. Ornith has thinking enabled without
an unsupported effort override. The serving profiles and effective request
parameters are recorded; neither label means the models spend equal time
reasoning.

The runner freezes each local workspace **before hidden grading**. The grader
and the frontier repeats get independent copies. Otherwise the checks themselves
could leave artifacts that contaminate the next model's starting point.

## What I count—and what I do not

### Frontier tokens are the primary resource measurement

I count every frontier request in the coding session, including repeated
context and tool turns. The total is **input tokens plus output tokens**.
Cached input is already a subset of input; reasoning is already a subset of
output when the provider reports that accounting. I do not add either twice.

The records retain the raw provider responses, request identities, cache usage,
reasoning usage when exposed, and stop reasons. Missing telemetry is unknown,
not a free request. Hidden grading and editorial work are not frontier solver
usage.

### Fewer tokens and a lower bill are different answers

Cached input and generated output have different prices. A workflow can use
fewer total tokens without reducing its catalog-rate cost by the same fraction.
I retain the separate buckets rather than treating all tokens as interchangeable.

This frontier run uses a **Codex subscription**. Dollar figures in the tooling
are catalog-rate equivalents, not additional API charges on my invoice. They
are useful for understanding the resource mix, not proof of cash saved.

I also do not call local inference free. This pilot does not establish a whole
hardware-cost or energy saving. Local tokens, local compute and developer
waiting are separate from the frontier token count.

### Waiting time belongs to a complete workflow

The main clock starts with the local model resident and ends when the frontier
submits. It includes local work, handoff preparation, tool checks and frontier
work. Cold model loading is recorded separately.

Each repeated frontier session is a separate hypothetical workflow. I add the
shared local duration once to each, not the runtime of the sibling review. The
actual campaign runtime and the waiting time for one task are different things.

Completed checkpoints are saved before moving on. A graceful pause finishes
the active stage, and resume skips completed inference. That matters here:
recovering from a stopped runner must not quietly become “try the model again
until it passes.”

<!-- hybrid-results:start -->
## Completed pilot: fewer tokens, but not the same correctness

**Results: 20 November 2026. All 168 sessions finished.** All five
configurations now cover the same 12 tasks. Each row below includes 24 frontier
submissions: two per task. Failed submissions stay in the token and cost totals.

| Workflow | Frontier tokens | Token saving | Catalog equivalent | Mean extra wait | Final passes |
| --- | ---: | ---: | ---: | ---: | ---: |
| Frontier-only | 1,707,427 | — | $1.508 | — | 20/24 |
| Qwen, 3 min | 1,159,476 | 32.1% | $1.163 | +2.73 min | 18/24 |
| Qwen, 10 min | 1,215,908 | 28.8% | $1.137 | +4.41 min | 12/24 |
| Ornith, 3 min | 1,416,169 | 17.1% | $1.367 | +2.68 min | 18/24 |
| Ornith, 10 min | 1,144,182 | 33.0% | $1.247 | +5.28 min | 16/24 |

Tokens and catalog equivalents are totals across each row's 24 frontier
sessions. Extra wait is the mean paired workflow difference per task, not the
campaign runtime or a worst-case guarantee. Catalog equivalents exclude local
compute and are **not additional subscription charges**.

All four hybrids reduced frontier token usage in aggregate. **None matched
frontier-only's observed final pass count on the full frozen sample.** Under my
original rule—save tokens without a lower observed pass rate—there is no
qualifying hybrid winner, however much extra waiting I allow.

That is different from saying local models contributed nothing. It means the
token saving came with a correctness trade-off in this run. Frontier-only also
failed some checks; an uncapped frontier agent did not guarantee a finished,
correct task.

### Dense versus MoE: the short allowance was the useful comparison

At three minutes, Qwen and Ornith ended with the same aggregate pass count and
almost the same mean extra wait. Qwen left the frontier less token work. A
faster local architecture did not automatically make the finished workflow
meaningfully faster under these announced allowances.

The ten-minute results do not support “give the local model longer and the
frontier will have less to fix.” Qwen used more frontier tokens and passed fewer
checks than its three-minute configuration. Ornith saved more tokens at the
longer allowance, but also passed fewer checks than its short configuration.

The raw token minimum belongs to Ornith's longer attempt; the lowest catalog
equivalent belongs to Qwen's longer attempt. Neither is the answer to my
correctness-constrained question. Cache mix and output pricing also matter:
token savings are not the same percentage as catalog-cost savings.

### Useful handoffs and expensive detours both happened

These examples use the same completed pairs as the aggregate table. They show
why I would not choose a handoff policy from local solo accuracy alone.

| Task / local allowance | Frontier token change | Extra wait | Final passes: alone → hybrid |
| --- | ---: | ---: | ---: |
| Home Assistant multi-series / Qwen 3 min | 59.4% fewer | +1.1 min | 2/2 → 2/2 |
| Massif chain / Ornith 3 min | 64.2% fewer | +2.5 min | 2/2 → 2/2 |
| Demand queue / Qwen 10 min | 10.2% more | +10.1 min | 2/2 → 2/2 |
| Generation overrides / Ornith 3 min | 54.6% more | +3.1 min | 2/2 → 0/2 |
| Snapshot payback date / Ornith 3 min | 35.4% fewer | +1.9 min | 1/2 → 2/2 |
| Snapshot payback date / Qwen 10 min | 29.4% fewer | +2.9 min | 1/2 → 0/2 |

The first two are useful local-first outcomes under the observed checks. The
generation-overrides case is the opposite: extra waiting, more frontier tokens,
and neither final submission passed. The payback-date task changed direction
with the local model and allowance.

The drainage task is another warning: every configuration failed both final
checks. Its lower hybrid token counts still contribute to aggregate savings.
They are not evidence of cheaper successful delivery.

### One disputed task changes the recommendation

The report also removes each task in turn and recomputes the comparison. This
is a sensitivity check, not permission to delete inconvenient failures.

Without the disputed winter-snow task, frontier-only and Ornith's short
configuration both pass **18/22** final checks. On those same 11 tasks, Ornith
uses **17.7% fewer frontier tokens**, for **2.68 extra minutes on average**.
Its catalog equivalent falls by 9.7%, not 17.7%.

That makes the short Ornith workflow eligible under the aggregate correctness
floor on that subset. It does not prove equal reliability: the configurations
still fail different tasks, and the two frontier reviews share a local patch.

Removing generation overrides also makes short Ornith eligible; removing the
partial-VRAM task makes short Qwen eligible instead. Three of the twelve
leave-one-task-out comparisons change the recommendation. That is a fragile
answer, not a stable model ranking.

I retain the full-sample result as the primary result. The snow omission is
reported alongside it because the grader contract is disputed—not used to
quietly promote a preferred model.
<!-- hybrid-results:end -->

## An uncomfortable complication: the grader can be too specific

The winter-snow task is why I am not presenting the current pass counts as
unquestionable measurements of model quality.

Its prompt asks for at least 70% snow coverage, altitude/aspect/seeded variation
within the remaining range, and dimmer valleys than summits. The hidden grader
also requires the exact historical formula: an affine remapping of the original
clamped quality, sampled at particular coordinates and elevations.

Qwen's submitted solution instead normalizes the field per terrain map before
mapping it into the winter coverage range. Both frontier reviews left it
unchanged. The hidden checks rejected it.

A separate read-only probe of that actual patch found the requested coverage
bounds, deterministic seeded variation and dimmer valleys than summits in a
mixed-elevation map. However, normalizing each map also removes absolute
altitude shifts between otherwise uniform low and high maps.

Is that last property forbidden by the task? The intended implementation says
yes. The written prompt does not make the absolute calibration clear enough to
justify treating every other mapping as wrong.

That is a contract ambiguity and a reference-overfitting risk—not proof that the
candidate satisfies every intended requirement, and not clean evidence of a
model mistake. A historical reference passing its own tests does not establish
that all prompt-compatible alternatives pass too.

I briefly requested a graceful pause to inspect this, then continued the
**same frozen protocol**. I have not edited the grader or rewritten the saved
failure labels. The full-sample table above includes the snow task; the
explicit omission check shows how much the recommendation depends on it.
The audit covers the two tasks discussed here, not all twelve graders.

The payback-date failure was different. A frontier submission passed
`studio_db.LOCAL_TZ` directly to `datetime.astimezone()`. The grader supplies a
string, and the actual historical dependency also defines it as
`"Europe/Warsaw"`. That is a real production-interface error, although the prompt
would be clearer if it explicitly stated the type. Its visible smoke check
only imports the module; the snow smoke check only checks output shape.

Neither a confident final answer nor a passing smoke check is enough. But
neither is an unexplained red hidden-test result.

## The experiment itself needed repairs

The run was not uninterrupted. First, an intended local deadline left the
upstream stream waiting for final usage telemetry. Cleanup then treated that
expected cutoff as an infrastructure stop. I fixed the cancellation path and
continued in a new recorded revision. The interrupted local patch kept its
original failing grade, time and partial usage; I did not regenerate it until
it passed.

Later, another client reached the model router outside the metered proxy and
swapped out Ornith. The logs established that route, not the exact caller's
identity. I explicitly retried only the interrupted local attempt from clean
input, retaining the old failure and all healthy checkpoints. A model-lifecycle
reservation protected the remaining Ornith work and released when it finished.

These recoveries matter to interpretation. The final dataset carries older
measurements across recorded control revisions, including their original timing.
It is not one uninterrupted run with identical controls throughout. The final
matrix has no unresolved infrastructure stage, but the earlier operational
failures have not disappeared from its history. I would want a clean replication
before treating small timing differences as model properties.

The comparison uses one serial task workflow, not a pipelined campaign. A
separate pipeline implementation has not been exercised in this pilot. I cannot
claim measured overlap savings or infer user-visible latency from it.

## So, is a hybrid approach worth it?

For reducing frontier token usage, this pilot gives a qualified **yes**:
useful local handoffs happened, and aggregate frontier usage fell. For my
stronger requirement—save tokens without lowering observed final
correctness—the full-sample answer is **not yet**.

I would not switch my default workflow based on these results alone. The short
Ornith configuration is worth investigating after resolving the snow contract;
the short Qwen configuration leaves less frontier token work on the full sample
at the same aggregate pass count as short Ornith. Neither observation settles a
general dense-versus-MoE choice.

The next step is not to keep extending local time until a winner appears.
It is to clarify disputed contracts, repeat independent local attempts, and
test a handoff policy against the same frontier baseline. These two fixed
allowances do not locate an optimum between them or establish an adaptive
fail-fast policy. Models ran in blocks rather than randomized order, so patch,
cache and provider variation are also part of this small experiment.

Twelve deliberately difficult tasks from my projects cannot establish a
universal ranking. Equal aggregate passes can hide different failing tasks.
Tokens, catalog equivalents, actual subscription spending, local compute and
my willingness to wait remain different questions.

## Evidence and later updates

The completed results section keeps its `hybrid-results` markers for later
updates. The source is the saved final report, individual outcomes, raw request
records and grader audit in my `llm-optim-sweep` checkout. The standard read-only
command is `mise exec -- python3 hybrid_progress.py --json`.

Recovery directories reference their parents; they are one evidence chain, not
three independent benchmarks to add together. The report uses the selected
stage outcomes once. Changed task contracts, new models, new handoff policies
or revised graders need a separately identified experiment, not replacement
labels for inconvenient failures.

<!-- hybrid-evidence
results_date: 2026-11-20
report: hybrid-runs/20261120-qwen-ornith-sol61-ornith-gpx-retry/report.json
report_sha256: 7f132cad117d766dc2ae8d3d06282ee0641de9c0e56186db38de1fdf4b635943
lineage:
  - hybrid-runs/20261120-qwen-ornith-sol61-pilot
  - hybrid-runs/20261120-qwen-ornith-sol61-deadline-continuation
  - hybrid-runs/20261120-qwen-ornith-sol61-ornith-gpx-retry
completion_receipt: router-reservation.json, released 2026-11-20T19:23:35.938525Z
frontier: native OMP openai-codex/gpt-6.1-sol, high effort
scoring: frozen original grades, full sample primary; omissions are sensitivity only
-->
