---
layout: post
title: "I tried 25 spec and planning tools. None worked out of the box."
date: 2026-12-19
---

*Work diary, night of Friday 18 to Saturday 19 December 2026, roughly 8 pm to 2 am*

**In short:**

- I ran about 25 public spec-writing frameworks and skill packs against the same product idea. None of them turned it into a design I could use without heavy help.
- The ones that ran on their own over-engineered: they invented requirements I never asked for, and several got a key rule wrong. The careful ones stopped to ask me something at nearly every step.
- My own custom design agent didn't work either, even after I added some good ideas borrowed from these tools.
- BMAD came closest. It gave me a decent overall design, but only after more than an hour of my own effort.

## Why I spent the evening on this

I'm building a small, self-hosted agent harness, modeled on a larger agent platform I use as a reference. For the design and planning stages I'd been using my own home-grown AI agents, and they weren't working. They had two problems.

The first was **over-engineering**. The design documents came out long and elaborate, full of components and rules the product didn't need yet, and the plans built from them were far heavier than the product.

The second was **too much human intervention**. To get anything good out of the agents I had to keep stepping in: answering questions, correcting assumptions, cutting scope back. The point of agents is that they should carry the work.

I wondered whether I was reinventing something that already exists. Stephan Miller had recently written a long comparison of the popular frameworks: [BMAD vs Spec Kit vs OpenSpec: Which Fits Your Project Size](https://www.stephanmiller.com/bmad-spec-kit-superpowers-openspec-which-agent-skill-framework-fits-your-project-size/). He mapped about 25 candidates by project size. His research was mostly reading repositories and documentation, so I decided to actually run them against my project.

## What I asked for

Every tool got the same "zero-day" prompt: the raw product idea, written exactly as I'd type it on day one. In summary:

- up to ten users signing in with GitHub from a normal browser, with every session visible to everyone;
- a single Ubuntu server instead of the cloud, using open-source PostgreSQL for sessions and memory;
- long-running agent sessions that can be stopped, resumed and recovered after a crash, where every agent action uses the identity of the person whose message triggered it;
- the GitHub Copilot SDK as the agent engine, carrying a task through design, code, a pull request, review comments, CI and merge;
- isolated workspaces to build and test in;
- and, for any design question, check the reference platform's source code first.

The full prompt is at the end. Each tool could read the reference source but couldn't change anything.

I judged each tool against my two problems. On over-engineering: did the spec stick to what I asked, or pad it with components, limits and targets I never requested? On intervention: a tool that writes a complete spec on its own is ideal, and one final approval at the end is acceptable. A tool that keeps stopping midway to ask questions is not what I'm after.

## How the trials ran

The tools ran in six parallel groups. Each first got one unattended attempt. Because some tools are designed to ask questions, a second "assisted" pass let a coordinating agent answer them as my stand-in. Those answers were labeled as simulated and never counted as my approval.

Different tools ended up on different AI models, so this is a practical comparison, not a controlled one.

## Results at a glance

| Tool | What it produced | How much of me it needed | What went wrong or stood out |
|---|---|---|---|
| BMAD | Brief, PRD and architecture drafts | Stopped at setup questions; drafts only with help | Heavy process, but the best solution design of the night |
| Spec Kit | Full spec and plan | No questions once running | Invented requirements I never asked for |
| PStack | Nothing | Could not run | Needs a multi-model review tool my setup doesn't have |
| Superpowers | Brainstorming notes only | Asked repeatedly | Still wanted me to choose an architecture after four rounds |
| Matt Pocock's skills | Seven-section draft spec | Asked, then drafted | Merge policy and cancellation left open |
| Addy Osmani's agent-skills | Module map only | Needs approval before any spec | Built-in human gate before each spec |
| OpenSpec | Complete change proposal, specs and tasks | None | Only complete unattended plan in its group; one real identity mistake |
| cc-sdd | Roadmap, briefs, one feature spec | Asked, then needed fixes | Task review failed twice; not ready to build |
| Conductor | Partial product documents | Eleven simulated answers | Stopped at a mandatory commit step |
| Spec Kitty | Nothing | Asked permission to commit | No spec produced |
| GSD Core and original GSD | Requirements and phase plans | Three to four answers | Reasonable output after several questions |
| GSD2 | Chat previews only | Could not finish | Missing runtime tools |
| Planning with Files | Plan, findings, requirements matrix | One answer | Added some unrequested assumptions |
| Ralph (original) | PRD with 26 stories | Five questions, one answer | Added several features I never asked for |
| Ralph for Claude Code | Three converted files | None | Converts existing requirements, doesn't discover them |
| Awesome Copilot create-specification | One compact spec | None | Cheapest useful result |
| Cavekit | Compact spec with invariants and tasks | One final approval | Assumed operators approve repositories |
| Ruflo | Eight drafts | Assisted revision | Broken data model; expensive |
| Oh My OpenAgent | Draft only | Waited for approval | No plan |
| Task Master | Not run | — | Needs an existing PRD |
| Kiro | Not run | — | Proprietary editor not available |
| wshobson agents | OpenAPI draft | None | API specialist, not a product spec writer |
| gstack office-hours | Three product alternatives | Waited for approval | Product-validation tool, not a spec writer |
| ECC plan-prd | PRD with milestones | Four answers | Eight open questions remained |
| Compound Engineering | Very long plan with self-review | None after a retry | Wrong default identity; most expensive |
| Agent OS | Nine-task plan in chat | Assisted, then declined | Didn't write files |
| QualityLayer (Pilot Shell) | Not run | — | Runtime missing; licence restricts product use |

PRD stands for product requirements document.

## Tool by tool

### The heavyweights

**[BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)** walks you through a product brief, a PRD, user-experience design, architecture and stories, with a persona agent for each step. Unattended, it went nowhere: the install asks mandatory setup questions. With the stand-in answering, it produced a brief, a PRD and an architecture, all still drafts, with open questions about who keeps acting when work continues and who can merge. Its [BMAD Loop](https://github.com/bmad-code-org/bmad-loop) add-on runs an epic unattended, but only once a plan already exists.

**[PStack](https://github.com/cursor/plugins/tree/main/pstack)** couldn't run at all. Its architecture command needs a panel of several models reviewing each other, which my setup doesn't have, and it refused to fall back to one model. That's a limit of my environment, not proof the tool is bad.

### The middleweights

**[Spec Kit](https://github.com/github/spec-kit)**'s installer failed on my machine, so the trial used its official templates directly. It was thorough: 6 user stories, 40 functional requirements, 11 success criteria, then a plan with research notes, a data model and 4 interface contracts. But it filled the gaps with its own inventions, such as a 30-second deadline for stopping a run and an 80 percent user-satisfaction target, and it let anyone stop or resume anyone else's work. Its own "assess" extension said the spec still needed clarification.

**[Superpowers](https://github.com/obra/superpowers)** is Miller's pick for mid-size apps, and it disappointed me most relative to its reputation. It stopped in brainstorming to ask whose identity should carry pull-request work, and after four rounds of stand-in answers it still insisted on a real human choosing between three architectures. It never wrote a design document.

**[Matt Pocock's skills](https://github.com/mattpocock/skills)** are small and composable, built around a "grill me" conversation. It first stopped to confirm the testing boundary. With help, it produced a seven-section draft with 46 user stories, but merge policy and cancelling queued work were still open.

**[Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills)**' [spec-driven-development skill](https://github.com/addyosmani/agent-skills/blob/main/skills/spec-driven-development/SKILL.md) proposes a module map and waits for a human to approve it. That human gate is stated in three places in the skill, and it sits before every spec. It proposed ten modules, which came down to six with help.

### The lightweight spec writers

**[OpenSpec](https://github.com/Fission-AI/OpenSpec)** was the standout unattended run: eleven documents with 48 requirements, 78 scenarios and 56 tasks, passing its own strict validation, with no questions asked. Its one real mistake mattered: on a manual resume it let a different user take over unfinished work, which quietly changes whose identity the agent acts under.

**[cc-sdd](https://github.com/gotalab/cc-sdd)** asked me to confirm how to break the product down. With help it produced a roadmap, seven feature briefs and one feature's requirements and design, but its own task review came back "needs fixes" twice.

**[Conductor](https://github.com/gemini-cli-extensions/conductor)** took eleven stand-in replies to get partial product documents, then stopped at a mandatory Git commit step.

**[Spec Kitty](https://github.com/open-kitty/spec-kitty)** set itself up after a dependency workaround, then stopped to ask permission because its first mission makes a commit. No spec.

### The "get it done" and loop family

**[GSD Core](https://github.com/open-gsd/gsd-core)** and the archived original **[Get Shit Done](https://github.com/gsd-build/get-shit-done)** both stopped at a gate about plan granularity. After three or four answers they produced 35 to 46 requirements in 4 or 5 phases: reasonable, but not unattended. **[GSD2](https://github.com/gsd-build/gsd-2)** only gave chat previews because its milestone tools weren't available.

**[Planning with Files](https://github.com/OthmanAdi/planning-with-files)** wrote a plan, findings and progress log on its own, and after one answer a 14-item requirements matrix. It slipped in assumptions I never made, such as local-network-only access.

**[Ralph](https://github.com/snarktank/ralph)** asked five questions, and after one answer wrote a PRD with 26 user stories. Like Spec Kit, it added things I didn't ask for, such as a five-minute permissions cache. **[Ralph for Claude Code](https://github.com/frankbria/ralph-claude-code)** converts requirements you already have; it doesn't do discovery.

### Catalogs and orchestrators

**[Awesome Copilot](https://github.com/github/awesome-copilot)**'s [create-specification skill](https://github.com/github/awesome-copilot/tree/main/skills/create-specification) quietly wrote one eleven-section spec, asked nothing and cost only about 29 credits. Cheapest useful result of the night.

**[Cavekit](https://github.com/JuliusBrussee/cavekit)** wrote a compact spec with nine system invariants and seven tasks, then ended with "Spec OK?": exactly the single final approval I said I could live with. It did assume that an operator approves which repositories can be used.

**[Ruflo](https://github.com/ruvnet/ruflo)** produced eight drafts, but its data model was invalid YAML, still broken after an assisted revision, and it cost 231 credits.

**[Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent)** stopped at a draft and an approval gate. No plan.

**[Task Master](https://github.com/eyaltoledano/claude-task-master)** needs an existing PRD, and **[Kiro](https://kiro.dev/)** is a proprietary editor I don't have, so neither ran. **[wshobson's agents](https://github.com/wshobson/agents)** only offered an API specialist, which wrote an OpenAPI draft, not a product spec.

### Role-based and workflow tools

**[gstack](https://github.com/garrytan/gstack)**'s "office hours" offered three ways to validate demand and stopped at an approval gate. It's a product-thinking tool, not a spec writer.

**[ECC](https://github.com/affaan-m/ECC)**'s plan-PRD command needed four answers and still left eight open questions.

**[Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin)** produced a 10,000-word plan on its retry and corrected itself in 27 places. It defaulted to acting as whoever sent the latest message, the wrong identity rule, and cost about 1,192 credits, by far the most.

**[Agent OS](https://github.com/buildermethods/agent-os)** wrote a nine-task plan in chat with help, but declined to write anything to disk.

**[QualityLayer](https://github.com/maxritter/qualitylayer)** wasn't run: its runtime wasn't available, and its licence restricts product use.

## What the trials showed

None of the tools solved both of my problems. They traded one for the other.

On intervention, only a handful produced something on their own: OpenSpec, Spec Kit, the Awesome Copilot skill, Cavekit and Compound Engineering. Nearly everything else stopped to ask, often repeatedly. For Superpowers, Addy's skills and BMAD, the checkpoints are deliberate.

On over-engineering, the tools that finished alone mostly filled the gaps themselves: Spec Kit's stop deadline and satisfaction target, Ralph's permissions cache, Compound Engineering's 10,000 words. A spec that looks complete may simply have made up the parts it wasn't told, and every invented requirement is something I later have to find and remove.

And several got the one subtle rule in my prompt wrong, that the agent acts as the person who triggered it: OpenSpec on manual resume, Compound Engineering by following the latest sender, Spec Kit by letting anyone stop or resume anything.

Miller sorts tools by project size. After running them, the question that mattered to me was how much of my attention each one needs, and the answer was "too much" or "not enough to get it right".

## BMAD: a decent design, at over an hour of my time

The best design of the night came from BMAD, and I had used it by hand on this project before. Its solution design was genuinely good: two processes, one PostgreSQL database, a table comparing each part with the reference platform, and a rollout in four stages.

But getting there cost me more than an hour. BMAD's walkthrough asks question after question. Some of the alarming numbers it ended up with, such as 100 concurrent runs and 72-hour limits, were just quick answers I'd typed to get through its prompts, not real requirements. Its epics split the work into about 28 requirements that could have been about 6. I then spent more time editing the design by hand: giving each user their own Copilot SDK client so credentials can't leak between people, moving builds and tests into a dev container, dropping a separate "Runner" component the reference platform doesn't have, and bringing back the system invariants.

So BMAD gave me a decent overall design, but with far more human effort than I want to spend on every feature.

## My own agent didn't work either

Before and after the benchmark, I tried to fix my own design and planning agents with the best ideas I'd seen:

- a writing budget of about 3,000 words, so the design spends its words on what matters;
- checking the reference source code before asking me anything;
- an eight-section design template distilled from BMAD's solution design: purpose and scope, architecture, functional design, system invariants, non-functional requirements, user scenarios, design decisions and deferred decisions;
- a single final approval at the end, as in Cavekit;
- a loop where the planner sends real design gaps back to the design agent instead of guessing or stopping;
- dropping my "infrastructure first" planning rule, which produced heavy early milestones;
- removing my pre-build simplification reviewer, which in testing added checks but never removed anything, and used about 44 percent of one planning round's credits.

Some of these helped in isolated trials. The 3,000-word budget took one design from about 8,200 words to about 2,900, though the shorter version quietly lost some important safeguards. But taken together, my own agent still didn't give me the design I wanted. I'm in the same place as with the public tools.

## Where this leaves me

Every option I tried, public or my own, failed in one of two ways: it ran alone and over-engineered, or it needed me throughout. The one that produced a design I'd actually use, BMAD, needed over an hour of my attention.

I've come to accept that some human interaction is required to turn a raw idea into a good design. What I haven't found yet is a tool that spends my time only on the decisions only I can make. The ones I'd still reach for as parts: OpenSpec as an example of a clean unattended spec, Spec Kit as a completeness checklist, Cavekit for its compact invariants and single "Spec OK?" gate, and the Awesome Copilot skill for a quick, cheap first draft.

## Caveats

Each tool ran once, on whatever model it was routed to, so these are impressions from single samples, not measurements. Answers in the assisted runs were simulated by a stand-in. Several tools were blocked by my environment, which says nothing about how they behave elsewhere. No product code was built from any of these specs.

## Reference: the zero-day prompt

This is the product request every tool received, with the name of the reference platform replaced by `<reference>`. Each trial placed it below a separate block of experiment instructions.

```text
1. Task: build an <reference>-lite based on <reference>.

- Allow up to 10 users, each with GitHub auth
- Users use browsers such as Edge to access the system
- All user sessions are public to all. No private sessions
- Assume the main scenario is to support agent-first coding

2. Environment: strip off all Azure dependency, and replace with an Ubuntu v26 server which sits in the same internet as the users'.
3. Database: OSS PostgreSQL for database. Support session and memory, as well as their common agent tools e.g. search, query, read and write.
4. Sessions:
Support long-running session. Can stop, resume, and occasionally recover from unexpected failures (e.g. internet disconnection, system reboot, system crashes and etc.).
The user identity of the user message is used to support all agent activities responding to the user message.
Use Copilot SDK as the basic harness, with a full autonomous workflow to support typical coding task: start from a user task, design, code, create PR, manage PR comments and CIs, and finally merge. Human attention is only required when failures happen.
5. Leverage techniques such as worktree, dev container or sandbox to make implementation more efficient and secure.

For any design question, first refer to <reference>'s source code for answer. If no answer found, consider if it's necessary to build in such unseen component or feature.
```
