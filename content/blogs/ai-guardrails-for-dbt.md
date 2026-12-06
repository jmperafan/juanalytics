---
title: 'AI Guardrails for dbt'
description: "I'm giving this talk at the NYC dbt Meetup on Dec 10. Here's the short version, plus the slides and sources to go deeper."
pubDate: 2026-12-05
heroImage: '/blog/ai-guardrails-for-dbt-cover.webp'
tags: [dbt, Artificial Intelligence, Data Governance]
---
On December 10, I'm talking about AI guardrails for dbt projects at the [NYC dbt Meetup](https://www.meetup.com/nyc-dbt-meetup/events/317303493). If you can't make it, here's the short version, with links to the docs for each tool and the slides to download at the bottom.

## Slides

[Download the full deck (PDF)](/blog/ai-guardrails-for-dbt-slides.pdf)

## The Job Changed

Writing code used to be the bottleneck. More output meant hiring more people or becoming better at writing code. Right now, a one-person team can now deploy the same amount of code that a large team a few years back. Consequently, even small teams are now running into scale issues that only large data teams had to worry about.

![A single highlighted person icon among a grid of greyed-out ones.](/blog/ai-guardrails-for-dbt-one-person-team.webp)

Agents write the code now. The complexity of data worked has shifted to the validation step.

## Big Idea 1: Make It Deterministic

A prompt like "rename every column to snake case" is probabilistic. Not a guarantee. It is similar to asking your teammates to do it. They might still forget, specially if you have a long list of requirements. AI is exactly the same, only difference is that your teammates actually care about being fired.

The solution is asking AI to write a script that does it. After that, you don't need AI anymore. It is not always possible or practical, but every tasks that can be done deterministically should not be delegated to an agent.

![Side by side: dice icons labeled probabilistic (prompts, context, skills) next to a terminal icon labeled deterministic (scripts, hooks, pre-commit, CI/CD).](/blog/ai-guardrails-for-dbt-deterministic.webp)

## Big Idea 2: Validation Is the New Bottleneck

There's a spectrum here, in order of how much you can trust it:

1. Ask a human to review the output
2. Ask the agent to check its own work
3. Write a script validates the output
4. Enable strict defaults that actively block bad code

Most teams are stuck at 1 or 2, assign human reviewers and adding validation steps to the prompt. Neither of these methods is fool proof. It is a better idea to have a comprehensive test suite that blocks PRs if any of them are not passing. Or, even better, using hooks to block agents from doing bad practices. For example, it is generally wise to block AI from doing a full `dbt build` without any `--select`.

## The Toolkit

dbt already comes with plenty of guardrails. If you are using dbt for your data workflows, you might already be familiar with version control, tests, CI/CD, semantic layers, modularity, configuration as code. Similar to how SQL needs these dbt features to be more robust and mantainable, AI also needs some practices and open protocols to make its output more secure, reliable, and cost efficient.

![Two parallel columns: dbt's guardrails (version control, modularity, tests, documentation, lineage, CI/CD, semantic layer, macros) plus AI's equivalents (AGENTS.md, prompts, context, skills, MCP, hooks, sub-agents, evals).](/blog/ai-guardrails-for-dbt-dbt-plus-ai.webp)

Here's where the pieces actually live in a repo:

![A directory tree for a dbt project, annotating .agents/skills as Skills, .github/workflows as CI/CD, CODEOWNERS as human review, .your-agent as Hooks, .mcp.json as MCP servers, .pre-commit-config.yaml as pre-commit, .sqlfluff as SQL lint rules, AGENTS.md as conventions, and dbt-bouncer.yml as dbt-bouncer.](/blog/ai-guardrails-for-dbt-the-map.webp)

### AGENTS.md

An open convention for briefing a coding agent on a project, the same way a README briefs a person. A README is written for a human to skim; AGENTS.md is a predictable, structured spot for what an agent needs: what the project does, the rules that never bend, and where to find everything else. It isn't tied to one vendor. Most AI coding tools now look for the nearest AGENTS.md in the directory tree before touching anything, which is what makes it worth writing once instead of once per tool.

[Read the spec →](https://agents.md/)

### Skills

A skill is a folder: a `SKILL.md` with instructions, plus any scripts it needs, that an agent loads only when a task matches its one-line description. The description stays in context cheaply at all times. The full instructions, and any scripts that run as real code instead of model guesswork, only load once a task calls for them. That's what lets a project carry dozens of skills without every one of them competing for space in the context window.

[Claude Code&#39;s Agent Skills docs →](https://code.claude.com/docs/en/skills)

### The dbt MCP Server

MCP (the Model Context Protocol) is an open protocol for connecting an agent to real external tools instead of letting it answer from memory. The dbt MCP server is dbt Labs' implementation of it: it gives an agent tools to run dbt commands, read lineage, pull model docs, and query the Semantic Layer directly against your actual project, so "what does this model do" gets answered by reading it, not guessing from the name.

[About the dbt MCP server →](https://docs.getdbt.com/docs/dbt-ai/about-mcp)

### The Semantic Layer

dbt's Semantic Layer lets you define a metric's aggregation and filters once, as code, instead of five dashboards each computing "revenue" a slightly different way. MetricFlow compiles that one definition to SQL on the fly for whichever tool or agent is asking, so every consumer gets the same answer.

[dbt Semantic Layer docs →](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl)

### Hooks

In Claude Code, a hook is a script you register that the harness runs automatically at a lifecycle event: before a tool call, after an edit, when the agent stops, whether or not the model would have chosen to run it. Exit code 2 blocks the action and hands the agent the reason, so it can fix the real problem instead of retrying blind.

[Claude Code hooks docs →](https://code.claude.com/docs/en/hooks)

### pre-commit

A framework for running checks (linting, formatting, your own scripts) on every commit, configured once in `.pre-commit-config.yaml`. It doesn't know or care whether the commit came from a person or an agent, and the same config runs again in CI, so `--no-verify` is the only way around it locally.

[pre-commit.com →](https://pre-commit.com/)

### dbt-bouncer

An open-source tool that reads your project's `manifest.json` right after `dbt parse` and checks it against rules you set in `dbt-bouncer.yml`: naming conventions, folder structure, required tests. Break a rule and the check fails, which fails the PR.

[dbt-bouncer docs →](https://godatadriven.github.io/dbt-bouncer/stable/)

### Sub-agents

A sub-agent is a second agent definition (its own markdown file, usually scoped to a narrower set of tools) that starts with fresh context and one job, like reviewing a diff. It has no memory of how the code got written, so it isn't anchored to the first agent's reasoning about its own output.

[Claude Code&#39;s sub-agents docs →](https://code.claude.com/docs/en/sub-agents)
