---
layout: blog
title: "Meet pegada-code: let's normalise sharing AI coding agent footprints"
date: 2026-12-03
author: Luís Cruz
tags: [green software, AI, AI coding agents, Claude Code, carbon footprint, energy, open source, transparency]
description: "More software is built with AI agents that mostly reread their own context. pegada-code estimates that footprint, and we invite everyone to share theirs."
image: /images/blog/pegada-code-ai-coding-footprint.jpg
---

> More and more software is now written with AI coding agents. Every session runs on servers in someone else's data centre, and none of that shows up in the repository. The commit history says who changed what. Nothing says what it cost to get there. We think that number should be as ordinary to publish as test coverage. Everyone knows AI has a footprint, so there is nothing to lose by talking about it. Let's start sharing ours.

<figure class="figure mb-4 d-block">
  <img src="/images/blog/pegada-code-demo.svg" alt="Animated terminal demo of pegada-code: the status line estimate grows during a session, then the project report shows energy and emissions ranges by token class and model, with cache reads at 97.6% of tokens but 16.0% of the estimated energy, and finally the README badge snippet" width="1356" height="878" class="figure-img img-fluid rounded mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">pegada-code at work: the live status line, the project report and the README badge. Demo from the pegada-code repository, made with synthetic data.</figcaption>
</figure>

## Why nobody shares it

Two reasons, mostly. Nobody has the number: your agent tells you how many tokens it used, maybe what it cost, but not the energy or carbon behind it. And it feels risky to publish. If the number looks bad, why put it on the front page of your project?

We don't think it looks bad. It looks honest. Nobody expects AI-assisted work to be free of impact, so a team that reports it is simply telling the truth about how the software was made. A team that doesn't report it isn't greener, it just hasn't looked.

We have been doing this for a while. Our recent posts, such as the ones on [the IEA's software efficiency gap](/blog/2026-11-02-iea-software-efficiency-gap/) and [the ISO/UNDP 53001 standard](/blog/2026-11-25-iso-undp-53001-software/), end with a short note on how we used AI and what it cost in energy and carbon.

This is how.

## pegada-code: a footprint meter for Claude Code

[pegada-code](https://github.com/GreenSeal-dev/pegada-code) is our open-source (Apache-2.0) plugin for Claude Code. *Pegada* is Portuguese for footprint. It estimates the energy (Wh) and carbon (gCO2e) of an AI coding agent's work in your project, from the tokens and models it uses.

It runs in the background. A hook records each session's token usage, for the main thread and any subagents, in a small ledger inside the project. On first use it backfills your existing Claude Code transcripts, so your footprint includes the work you have already done. Then `/pegada` gives you a report broken down by model, session, subagents and token class.

The part we like most is the live meter. Run `/pegada-setup` and your Claude Code status line gains a small seedling followed by the current session's estimate, for example "0.2 to 9.1 gCO2e" and "0.6 to 14 Wh". It grows as you work. A long refactor with several subagents moves it visibly. A quick question barely nudges it. Watching it move changes how you think about a session in a way a monthly report never does.

<figure class="figure mb-4 d-block">
  <img src="/images/blog/pegada-code-status-line.svg" alt="Claude Code status line showing the model, a seedling and the current session estimate: 0.2 to 9.1 gCO2e and 0.6 to 14 Wh" width="520" height="40" loading="lazy" class="figure-img img-fluid rounded mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">The live meter in the Claude Code status line, as the tool prints it (example values from the pegada-code README).</figcaption>
</figure>

## Most of what a coding agent does is reread its context

Here is the finding that shaped the tool. A coding agent doesn't send one prompt and get one answer. It works in a loop: read files, call a tool, think, edit, run the tests, and go again. At every step it re-sends its growing context to the model. Most of that context is served from the provider's prompt cache. In the Claude Code transcripts we have analysed, those cache reads are typically over 95% of a coding agent's tokens.

Per token, a cache read is cheap. The model skips most of the heavy computation for those tokens. But when they make up nearly all of the traffic, cheap per token is not the same as negligible. In this website's own repository, when we checked, cache reads were 96.7% of the tokens and about 18% of the estimated energy in the mid scenario. Depending on how cheap a cache read really is, that share ranges from about 6% to more than half, which makes it the most uncertain term in the whole estimate. Output tokens, under 1% of the tokens, were about 62% of the energy.

Estimators built for single API requests, such as [EcoLogits](https://ecologits.ai), let output tokens drive GPU energy and don't model prompt caching. For a chat request, where generating the answer dominates, that is a reasonable approximation. For a coding agent it leaves out most of what the agent sends. pegada-code keeps EcoLogits' values for output tokens, per-response overhead and embodied emissions, and adds separate terms for prompt processing and cache reads, worked out from first principles on the same hardware assumptions.

## Why you get a range

From outside the provider, nobody can measure the energy of a Claude response. The serving hardware, data centre, region and batch sizes are not disclosed. So pegada-code doesn't pretend. Its coefficients are derived from published models and first principles, and every result is a range with a low, a mid and a high scenario. The low end combines all the low values and the high end all the high ones, so the range is wide on purpose and shouldn't be read as a statistical confidence interval. Most of the width comes from the cache-read coefficient and the unknown carbon intensity of the grid behind the model.

Every coefficient is versioned and cites its source, and every report lists its assumptions. The headline counts only what Claude Code's transcripts log, so it is a lower bound. Usage that the transcripts don't record is quantified on a separate line and never mixed into the headline figure. If you want the details, or want to argue with them, [METHODOLOGY.md](https://github.com/GreenSeal-dev/pegada-code/blob/main/METHODOLOGY.md) has all of it. We would welcome the argument.

## One footprint for the whole team

A footprint that lives on one laptop isn't much use to a team. The ledger holds only model ids, token counts, timestamps, session ids and a few flags such as the subagent type. No prompts, no code, no file paths. It is git-ignored by default, so the ledger stays on your machine unless you choose to share it.

If you opt in with `/pegada-setup` (or `pegada code setup --share`), the ledger is committed to the repository and marked with git's `merge=union` strategy. Each contributor's entries then merge cleanly into a single project-wide footprint. Everyone works as usual, and the report reflects everyone's agent use. Because the ledger stores tokens rather than energy, every estimate is recomputed at report time, so when the coefficients improve, your whole history benefits.

This makes it super easy for you to monitor and share the footprint of your software releases.

## Which tool, when

We are not the only ones who think this number should be visible, which is the best sign yet that the practice is spreading. Three other open projects deserve a look, each designed for a different job.

- **[EcoLogits](https://ecologits.ai)** from GenAI Impact estimates the energy and wider environmental impacts of LLM API requests, following a life cycle approach. pegada-code's output-token, per-response and embodied values are computed with EcoLogits' own equations and model data, and we couldn't have built the tool without it. **Use it if** you are building an application that calls LLM APIs and want the per-request footprint of your product in use, beyond carbon alone.
- **[PRISM](https://github.com/ustwo/prism-carbon)** is a VS Code extension that captures token usage from GitHub Copilot Chat, Claude Code and, if you opt in, LLM API calls made by your own scripts. It shows the results in a sidebar, in a status bar that colours your latest call green, amber or red against the percentiles of your own recorded calls, and in a dashboard with a timeline and a breakdown by model. Its per-model rates come from Jegham et al.'s "How Hungry is AI?" benchmark. **Use it if** your team works in VS Code, especially with Copilot Chat or with more than one assistant, and you want the numbers inside the editor.
- **Carbonlog**, from CNaught, is a Claude Code plugin ([CNaught-Inc/claude-code-plugins](https://github.com/CNaught-Inc/claude-code-plugins)) with its own status line and reports. It builds on a simplified version of the Jegham et al. model and estimates energy from inference time (time to first token plus generation time) multiplied by server power and data centre overhead. CNaught documents the method openly, limitations included, in its [methodology post](https://www.cnaught.com/blog/how-to-actually-measure-the-carbon-footprint-of-ai-code). **Use it if** you want a simple point estimate per session in Claude Code, based on each model's typical response time from public latency benchmarks.

Each of these fits the job it was designed for. For a project built with Claude Code, pegada-code brings a few things together that the others don't:

- **Cache reads get their own energy term.** The context an agent rereads at every step is neither ignored nor overcounted. pegada-code is the only one of these four tools that does this.
- **Ranges and embodied emissions.** Every result has a low, a mid and a high scenario, and includes the emissions of building the serving hardware. Of the three Claude Code tools here, it is the only one that does both.
- **A ledger for the whole team.** Token counts only, kept per project, shareable through git, and recomputed when the coefficients improve.
- **Gaps on the record.** Usage the transcripts don't log is reported on its own line.
- **A number you can see.** The live status line while you work, and the badge for your README.

So our view is simple: if your project is built with Claude Code, pegada-code is the tool to use.

## Put the badge on your README

<figure class="figure mb-4 d-block">
  <img src="/images/blog/pegada-code-readme-badge.png" alt="The README of the pegada-code repository on GitHub, with a green badge under the title reading AI coding CO2e 0.0562 to 2.35 kg" width="904" height="235" loading="lazy" class="figure-img img-fluid rounded border mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">The footprint badge at the top of the pegada-code README on GitHub, as of December 2026.</figcaption>
</figure>

The pegada-code repository shows its own footprint at the top of its README: a badge that, at the time of writing, reads 0.0562 to 2.35 kg CO2e for the AI coding that went into building it. We built a footprint tool with Claude Code, and it would be odd not to say what that cost.

That badge is the habit we want to spread. Installing pegada-code takes two commands in Claude Code:

```
/plugin marketplace add GreenSeal-dev/pegada-code
/plugin install pegada-code@pegada-code
```

Then run `/pegada` in your project to see the report, and `/pegada badge` to get a snippet for your README. Paste it in yourself, or simply ask Claude to add the badge to your README.

## Share the number

The tools will give different numbers for the same work, and that is fine. Debating whose estimate is better is a good problem to have. The bad problem is the one we have now, where most projects report nothing at all.

So: Claude Code project, use pegada-code. Copilot in VS Code, use PRISM. An application calling LLM APIs, use EcoLogits. Whichever you pick, publish the number. When a footprint badge is as common as a build status, we can finally talk about the cost of AI-assisted development with numbers instead of guesses.

Install [pegada-code](https://github.com/GreenSeal-dev/pegada-code), add the badge, and tell us what yours says. And if you want help measuring the footprint of the software you ship once it's running, [get in touch](/contact/).

### A note on AI use

We used AI (Claude, through Claude Code) to help research the tools, check the methodology and refine drafts. The analysis and the conclusions are the author's, and so is the responsibility for any errors. We estimate the AI work used between 0.22 and 0.66 kWh of electricity, corresponding to between 13 and 470 g CO2e. The range is wide because the carbon intensity of the electricity behind the model is unknown. The estimate is based on token counts with our open-source tool [pegada](https://github.com/GreenSeal-dev/pegada-code), the subject of this post.
