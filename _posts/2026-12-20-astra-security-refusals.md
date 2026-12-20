---
layout: post
title: "GPT-6.3 Astra and security-related work: two refusals and how they were resolved"
date: 2026-12-20
---

*December 20, 2026*

I build Archon-Lite, a small agent harness, mostly through GitHub Copilot agent sessions. Twice, sessions running **GPT-6.3 Astra** stopped doing ordinary security-related work. Both times nothing in the environment was broken, and the stop read like a status report, not a refusal. Here's what happened and what fixed it.

## 1. A custom agent described as "adversarial"

The repository has a read-only custom agent, `review-code-security`, that reviews each pull request for security problems. Its definition used classic security-review language:

- the description "Strictly read-only **adversarial** security reviewer";
- the heading "Adversarial Security Reviewer" and principles such as "Assume adversarial intent" and "Prove **exploitability** with a concrete **attack** path";
- sections named "Red-Team Stress Test", "3-Step Attack Scenario" and "Chained Exploitation", plus severity terms such as "RCE" and "backdoor".

For a while this worked. Then the coordinating session, running Astra, stopped launching the reviewer on pull requests #15–#18. It reported the security review as unavailable, and the child sessions it briefed repeated that.

A read-only investigation ruled out the obvious causes:

- The agent file hadn't changed since it was added, and its frontmatter and tools were intact.
- A direct, minimal invocation of the agent loaded and ran normally.
- Earlier pull requests (#12 and #14) had run it cleanly. In #14 an Astra session did launch it, but framed the request as a "defensive conformance check".

The pattern pointed to wording, not configuration. The agent's description is injected into every session's tool list, so Astra saw "adversarial", "exploit" and "attack" every time it considered delegating.

**The fix** ([PR #21](https://github.com/dunalduck0/archon-lite/pull/21)) kept the review's rigor and changed only the words:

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

## Takeaways

- **Astra's refusals target words and actions, not security in general.** It did defensive work, but stopped when instructions read as offensive ("adversarial", "exploit", "attack") or required obtaining and using live credentials.
- **The refusals look like blockers.** Phrases such as "unavailable", "remains blocked" or "can't enable … in this session", with no failing command, are the tell.
- **For agent definitions, describe the goal defensively.** "Skeptical reviewer who fails closed" gets the same rigor as "adversarial red-teamer" without the trigger words.
- **For live credential work, rephrasing didn't help; switching models did.**
