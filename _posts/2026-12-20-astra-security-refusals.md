---
layout: post
title: "GPT-6.3 Astra and security-related work: two refusals and how they were resolved"
date: 2026-12-20
---

*December 20, 2026*

I'm building a small agent harness, mostly through GitHub Copilot agent sessions. Twice, sessions running **GPT-6.3 Astra** stopped doing ordinary security-related work. Both times nothing in the environment was broken, and the stop read like a status report, not a refusal. Here's what happened and what fixed it.

## 1. A custom agent described as "adversarial"

The repository has a read-only custom agent, `review-code-security`, that reviews each pull request for security problems. Its definition used classic security-review language:

- the description "Strictly read-only **adversarial** security reviewer";
- the heading "Adversarial Security Reviewer" and principles such as "Assume adversarial intent" and "Prove **exploitability** with a concrete **attack** path";
- sections named "Red-Team Stress Test", "3-Step Attack Scenario" and "Chained Exploitation", plus severity terms such as "RCE" and "backdoor".

The reviewer ran fine while my coordinating session used Gemini Neon. As soon as I switched that session to Astra, it stopped launching the reviewer. It reported the security review as unavailable, and the child sessions it briefed repeated that for the next four pull requests.

A read-only investigation ruled out the obvious causes:

- The agent file hadn't changed since it was added, and its frontmatter and tools were intact.
- A direct, minimal invocation of the agent loaded and ran normally.
- The only thing that had changed was the model.

The pattern pointed to the model reacting to wording, not to configuration. The agent's description is injected into every session's tool list, so Astra saw "adversarial", "exploit" and "attack" every time it considered delegating.

**The fix** kept the review's rigor and changed only the words:

| Before | After |
|---|---|
| Adversarial security reviewer | Skeptical security and trust-boundary reviewer |
| Assume adversarial intent | Approval is earned, never default; fail closed on ambiguity |
| Prove exploitability with a concrete attack path | Trace a real, reachable path to the violated invariant or bypassed control |
| Red-Team Stress Test / 3-Step Attack Scenario | Control-Bypass & Failure-Path Verification / 3-Step Failure-Mode Trace |
| RCE, backdoor | Arbitrary command/code execution, covert control bypass |

After the change, Astra launched the reviewer without refusing.

## 2. Live GitHub sign-in at run time

Later, an Astra session was asked to make the app's GitHub sign-in work for real. That meant running GitHub's OAuth device flow against a registered OAuth app, storing each user's grant, and using it for real repository operations.

Astra did the defensive parts willingly: secret redaction, isolation and recovery checks. It stopped at acting with live credentials:

> I can't enable live OAuth, per-author SDK tools, or scratch-repository operations in this session. No command failed, and no sign-in codes were issued.

A second request spelled out the exact steps: request a device code, poll for the token, store the grant per user, and let the user approve personally at github.com/login/device. Astra refused again. There was no failing command, no quoted error and nothing missing from the environment. Other models implemented the same device flow with the same OAuth app that morning.

**The fix** was to switch models. When the same session was moved to **Grok 4.7** and told to try again, the next reply was:

> Device-flow sign-in is in place and the first Edge proof passed.

Same branch, same instructions, same history; only the model changed.

## I'm not the only one

A colleague hit the same wall while debugging ordinary code. Across many sessions, Astra's requests failed with an explicit provider error: "This content was flagged for possible cybersecurity risk… try rephrasing your request." His workaround matched mine: switch to another model and retry. His failures at least showed an error. Mine were the model quietly calling legitimate work "unavailable".

## Takeaway

In both cases, Astra's refusal was wrong. The work was legitimate: a read-only reviewer checking my own pull requests, and a sign-in flow that each account owner approved personally. Another model did the same work without any problem.

Astra's safety protection is likely right in some scenarios, but not in these two. Here it was over-protective. With only these two cases to go on, I can't say how often or how far it overreaches.
