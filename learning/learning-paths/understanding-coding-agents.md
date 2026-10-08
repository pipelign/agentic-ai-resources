# Understanding Coding Agents

> AI Use Disclosure: Codex was used to research, organize, and draft this guide.

How coding agents use context, tools, and feedback, and how to assess their work.

**Background:** Familiarity with reading code, repositories, tests, and reviewing changes. Optional: [Neural networks and language models](neural-networks-and-language-models.md).

## 1. Understand the model

- [How language models work](../../foundations/language-models/how-language-models-work.md) — generation, assistant training, and why convincing output can be wrong.
- [Reasoning models](../../foundations/language-models/reasoning-models.md) — intermediate work and its relationship to tool execution and evidence.

## 2. Picture the whole system

- [Why AI Is Actually Intelligent — Odd Hours Lab](../../foundations/agent-loops-and-autonomy/README.md#why-ai-is-actually-intelligent) — a roughly 15-minute conceptual bridge from language models to learned skills; watch before exploring how an agent uses those capabilities.
- [How agents work](../../foundations/agent-loops-and-autonomy/how-agents-work.md) — the model, runtime, tools, environment, and action loop.

## 3. Understand what the agent can see

- [What context engineering means](../../foundations/context-and-memory/context-engineering-and-memory.md#what-context-engineering-means) — selecting the information available to the model at each step.
- [Retrieval-augmented generation](../../foundations/context-and-memory/context-engineering-and-memory.md#retrieval-augmented-generation) — connecting retrieved passages to an answer.
- [State, memory, compaction, and caching](../../foundations/context-and-memory/context-engineering-and-memory.md#state-memory-compaction-and-caching) — preserving decisions and working state across a task.

## 4. Connect procedures to actions

- [The basic tool exchange](../../foundations/tool-use-and-integrations/skills-tools-hooks-and-delegation.md#the-basic-tool-exchange) — requests, execution, results, and the next action.

## 5. Follow one task from request to result

- [A worked example: fixing a browser interface](../../use-cases/software-development/agentic-coding-best-practices-2026-09.md#a-worked-example-fixing-a-browser-interface) — skill selection, investigation, reproduction, editing, and verification.

## 6. Understand feedback and completion

- [Harness engineering and executable feedback](../../use-cases/software-development/agentic-coding-best-practices-2026-09.md#harness-engineering-and-executable-feedback) — how the environment gives an agent useful evidence about its work.
- [Current working practices](../../use-cases/software-development/agentic-coding-best-practices-2026-09.md#current-working-practices) — task clarity, context selection, incremental changes, and review.
- [What the evidence does and does not establish](../../use-cases/software-development/agentic-coding-best-practices-2026-09.md#what-the-evidence-does-and-does-not-establish) — how to interpret claims about workflow effectiveness and productivity.

## 7. Bring human understanding into the picture

- [Geoffrey Litt: understanding as participation](../../use-cases/software-development/practitioner-workflows-and-commentary-2026-09.md#understanding-as-participation-geoffrey-litt) — why understanding a change matters for deciding what comes next.
- [Dex Horthy: amendment to RPI](../../use-cases/software-development/practitioner-workflows-and-commentary-2026-09.md#amendment-rpi-deferred-responsibility-and-cognitive-load) — his revised advice on code ownership, with a discussion of deferred responsibility and cognitive load.

[More videos](../../use-cases/software-development/practitioner-workflows-and-commentary-2026-09.md#videos-improving-quality-and-human-understanding) — software fundamentals, testing, and continuous feedback.

## Explore different working styles

- [How a harness discovers and uses a skill](../../foundations/tool-use-and-integrations/skills-tools-hooks-and-delegation.md#how-a-harness-discovers-and-uses-a-skill) — loading a procedure and its supporting resources.
- [Tools, MCP, hooks, and subagents](../../foundations/tool-use-and-integrations/skills-tools-hooks-and-delegation.md#tools-mcp-hooks-and-subagents) — integrations, event-driven checks, and delegated work.
- [Matt Pocock: a complete development workflow](../../use-cases/software-development/practitioner-workflows-and-commentary-2026-09.md#a-complete-development-workflow-matt-pocock) — how clarification, implementation, and review connect in practice.
- [Dex Horthy: keeping teams aligned in complex codebases](../../use-cases/software-development/practitioner-workflows-and-commentary-2026-09.md#keeping-teams-aligned-in-complex-codebases-dex-horthy) — the earlier RPI approach; read together with the amendment in step 7.
- [Published practitioner workflows](../../use-cases/software-development/practitioner-workflows-and-commentary-2026-09.md#published-practitioner-workflows) — approaches to planning, context, implementation, and review.

[Back to learning](../README.md)
