---
layout: post
title: "Three coding models on CWE-Bench: Sonnet, MAI Code, and Qwen4"
date: 2026-12-31
---

*Experiment run December 27–30, 2026*

*Updated January 2, 2027: added a second Qwen4 run with a two-hour agent timeout.*

**In short:** I ran Claude Sonnet 5.6, MAI Code 2.1, and a locally served Qwen4 through the same Copilot CLI harness on the same 100 defensive code-repair tasks, four times each. Sonnet had the highest average score and the most consistently solved tasks. MAI was close behind, solved the most tasks at least once, and had much lower recorded hosted-model cost. I ran Qwen twice after fixing its network path: once with the benchmark's one-hour timeout and once with a two-hour timeout. Both scored about 30%, far below Sonnet and MAI.

| Model | Passed / scored trials | Mean reward | Tasks passed at least once | Tasks passed 4/4 |
|---|---:|---:|---:|---:|
| Claude Sonnet 5.6 | 287 / 400 | **71.8%** | 78 / 100 | **63 / 100** |
| MAI Code 2.1 | 267 / 398 | 67.1% | **80 / 100** | 52 / 100 |
| Qwen4, 1-hour timeout | 120 / 399 | 30.1% | 48 / 100 | 13 / 100 |
| Qwen4, 2-hour timeout | 118 / 400 | 29.5% | 47 / 100 | 17 / 100 |

These are results on this benchmark and these model configurations—not a general ranking of the models.

## What I ran

[CWE-Bench](https://huggingface.co/datasets/collinear-ai/cwe-bench) contains 100 defensive audit-and-patch tasks across eight languages. Each task presents a vulnerable codebase and asks the agent to close the weakness without breaking legitimate behavior. A trial receives a binary reward: it passes only when the executable verifier confirms both that the exploit is closed and that the legitimate cases still work.

All four jobs used:

- the same 100 task revisions; I compared their recorded task checksums and they matched;
- four samples per task, for 400 scheduled trials per model;
- eight concurrent trials;
- Harbor's `copilot-cli` agent and Copilot CLI 1.0.129;
- high reasoning effort, with web search disabled;
- the benchmark's one-hour agent execution limit, except for the second Qwen4 run, which used two hours.

Sonnet and MAI used their hosted Copilot models. Qwen4 was served locally through an OpenAI-compatible vLLM endpoint on an A100. Its Harbor model name was `hosted_vllm/qwen4`; the actual model called in the logs was `qwen4`.

The result folders are `jobs/cwe-sonet-5.6`, `jobs/cwe-mai-code-2.1`, `jobs/cwe-qwen4-attemp2`, and `jobs/cwe-qwen4-2hour`. The first Qwen job, `jobs/cwe-qwen4`, is not included: it used a Dev Tunnel that hit its monthly bandwidth limit, causing widespread connection failures. After fixing the relay, the one-hour Qwen run attempted all 400 scheduled trials, but one CLI installation failed and left that trial unscored. I found no recorded Qwen model-server timeout events in its logs. I then reran Qwen with the agent timeout doubled to two hours; all 400 trials received scores and Harbor recorded no errors.

## Overall results

| Model | Valid scored trials | Passed | Failed | Invalid / void | Harbor exceptions |
|---|---:|---:|---:|---:|---|
| Sonnet 5.6 | 400 | 287 | 113 | 0 | 8 agent timeouts |
| MAI Code 2.1 | 398 | 267 | 131 | 2 | 1 agent timeout; 2 verifier voids |
| Qwen4, 1-hour timeout | 399 | 120 | 279 | 1 | 5 agent timeouts; 1 CLI download error |
| Qwen4, 2-hour timeout | 400 | 118 | 282 | 0 | None |

The mean reward in the first table is calculated over valid scored trials. For another view, dividing passes by all 400 scheduled trials gives 71.8% for Sonnet, 66.8% for MAI, 30.0% for Qwen at one hour, and 29.5% for Qwen at two hours. The two MAI verifier voids and one one-hour Qwen invalid trial have no valid score; they are not counted as scored task failures.

The exceptions also need context. All eight Sonnet timeouts still received a verifier score. MAI's one timeout was scored; its two unscored trials were verifier voids on the same Java task. In the one-hour Qwen run, five agents hit the time limit; three of those still passed verification and two scored zero. Its remaining exception was a GitHub Copilot CLI installer download that returned HTTP 504, leaving one trial unscored. The two-hour Qwen run had no agent timeouts or other Harbor exceptions. Exceptions are not additional runs beyond the 400 scheduled per job.

## Reliability across four samples

The headline mean hides how consistently a model solved each task. Here is the number of tasks with each count of passing samples:

For these counts and the pairwise comparison below, an unscored trial is not counted as a pass; it remains unscored rather than being classified as a verifier failure.

| Passing samples out of four | Sonnet 5.6 | MAI Code 2.1 | Qwen4, 1 hour | Qwen4, 2 hours |
|---:|---:|---:|---:|---:|
| 0 | 22 | 20 | 52 | 53 |
| 1 | 4 | 6 | 14 | 16 |
| 2 | 2 | 13 | 9 | 8 |
| 3 | 9 | 9 | 12 | 6 |
| 4 | 63 | 52 | 13 | 17 |

Sonnet's advantage is consistency: it passed all four samples on 63 tasks. MAI was less often perfect on a task but passed at least one sample on 80 tasks, two more than Sonnet. Qwen's two-hour run passed all four on 17 tasks, but still failed all four on 53. Both Qwen configurations received the same four samples per task.

For each task, I also compared the number of passing samples across runs:

| Pairwise comparison | First model had more passes | Tied | Second model had more passes |
|---|---:|---:|---:|
| Sonnet vs. MAI | 28 | 54 | 18 |
| Sonnet vs. Qwen4, 1 hour | 65 | 27 | 8 |
| Sonnet vs. Qwen4, 2 hours | 62 | 29 | 9 |
| MAI vs. Qwen4, 1 hour | 63 | 28 | 9 |
| MAI vs. Qwen4, 2 hours | 60 | 29 | 11 |
| Qwen4, 1 hour vs. 2 hours | 15 | 67 | 18 |

Sonnet alone passed at least one sample on 10 tasks where MAI never passed; MAI alone did so on 12. Against Qwen at one hour, Sonnet had 37 tasks it passed at least once that Qwen never passed; Qwen had 7 in the reverse direction. For the two-hour Qwen run those counts were 34 and 6. MAI's corresponding counts were 37 versus 5 for one-hour Qwen and 35 versus 7 for two-hour Qwen. The two Qwen runs tied on 67 tasks by total passes; the one-hour run did better on 15, while the two-hour run did better on 18. These are task-level comparisons, but the four attempts were independent samples, not identical seeded trials.

## Results by language

The table shows passing trials over valid trials in each language. The denominators are small for some languages, so these are descriptive rather than firm language-specific conclusions.

| Language | Sonnet 5.6 | MAI Code 2.1 | Qwen4, 1 hour | Qwen4, 2 hours |
|---|---:|---:|---:|---:|
| C | 28 / 40 (70.0%) | 29 / 40 (72.5%) | 12 / 40 (30.0%) | 13 / 40 (32.5%) |
| C++ | 38 / 56 (67.9%) | 37 / 56 (66.1%) | 25 / 56 (44.6%) | 25 / 56 (44.6%) |
| Go | 94 / 108 (87.0%) | 84 / 108 (77.8%) | 30 / 108 (27.8%) | 27 / 108 (25.0%) |
| Java | 38 / 60 (63.3%) | 34 / 58 (58.6%) | 18 / 59 (30.5%) | 18 / 60 (30.0%) |
| JavaScript | 41 / 60 (68.3%) | 37 / 60 (61.7%) | 12 / 60 (20.0%) | 11 / 60 (18.3%) |
| Python | 32 / 40 (80.0%) | 24 / 40 (60.0%) | 6 / 40 (15.0%) | 5 / 40 (12.5%) |
| Rust | 12 / 20 (60.0%) | 20 / 20 (100%) | 13 / 20 (65.0%) | 15 / 20 (75.0%) |
| TypeScript | 4 / 16 (25.0%) | 2 / 16 (12.5%) | 4 / 16 (25.0%) | 4 / 16 (25.0%) |

Qwen's Rust result is a notable exception to its overall score: the two-hour configuration passed 15 of 20 Rust trials, compared with 12 of 20 for Sonnet. MAI passed all 20. Both Qwen runs were weakest here on Python and JavaScript. With only four samples per task, I would treat these language differences as clues for further testing, not stable estimates.

## Time and usage

Median wall time per trial was 8.1 minutes for Sonnet, 15.6 minutes for MAI, and about 12.3 minutes for both Qwen runs. In the two-hour run, five agents actually ran longer than an hour (the longest ran about 91 minutes); one passed and four did not. The one-hour run had five agent timeouts, three of which nevertheless passed verification. Trial duration varies with task complexity, so it does not measure pure inference speed.

Harbor recorded $391.89 of hosted-model cost for Sonnet (usage was present for 392 trials) and $72.85 for MAI (399 trials). Those figures are the run's recorded usage, not invoices. Neither Qwen run recorded USD model cost because it used a local vLLM server; that does **not** mean it was free. The cost of the A100, power, and operating the model server is not included, so local and hosted cost are not directly comparable.

Across the runs, Harbor recorded roughly 800 million input tokens and 16.7 million output tokens for Sonnet; 1.59 billion input and 14.0 million output for MAI; 2.02 billion input and 19.2 million output for one-hour Qwen; and 2.27 billion input and 19.6 million output for two-hour Qwen. The local runs therefore used the most tokens, despite having fewer successful trials. Token accounting can differ by provider, so the counts are useful as reported workload, not as a direct measure of equivalent computation.

## What I take away

**For this task set, Sonnet was the strongest overall performer:** the best mean reward and the most 4/4 task solves. MAI came within 4.7 percentage points of Sonnet, solved slightly more tasks at least once, and had far lower recorded hosted cost. Qwen's two-hour run scored all 400 trials but reached only 29.5%; the one-hour run scored 399 at 30.1%. The longer timeout eliminated agent timeout errors but did not improve the aggregate reward.

The Qwen result is not explained by the old tunnel outage: that affected the excluded first attempt. In both later runs, the local model was reached; the two-hour run had no Harbor errors. Its 118 passes were two fewer than in the one-hour run. Since the attempts were independently sampled, that small difference does not establish that the longer timeout hurt, just as the two-hour configuration's extra 4/4 task solves do not establish a general gain. Overall, the extra hour gave a handful of agents more time, but did not materially change Qwen's aggregate benchmark result.

This was not a controlled academic benchmark. Models ran in separate jobs at different times; their sampling was not paired by seed; and the local and hosted inference stacks differ. The results are still useful for a practical decision about this harness and these tasks, but four samples per task are not enough to claim a universal model ranking. I would use the scores to decide what to test next, then examine the per-task failures before changing the default model.
