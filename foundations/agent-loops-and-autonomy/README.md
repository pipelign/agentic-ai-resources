# Agent Loops and Autonomy

How models, runtimes, tools, and environments interact, and what it means for an agent to act and complete a task.

## Start here

- [How agents work](how-agents-work.md) introduces the components and follows the agent loop. Intended for readers exploring agentic AI; no coding background is required.

## Video overview

### [Why AI Is Actually Intelligent](https://www.youtube.com/watch?v=XXkL64o0XAs)

- **Author or organization:** Odd Hours Lab.
- **Source type:** Educational explainer with research references in the video description.
- **Format:** Video, about 15 minutes.
- **Useful for:** A conceptual bridge from language models to the capabilities underlying agentic intelligence. The video argues that predicting text encourages a model to learn representations of the world, then connects those representations to skills developed through reinforcement learning.
- **Audience and prerequisites:** Readers seeking the big picture before exploring agent systems. Familiarity with the idea of next-token prediction is helpful; pair it with [How language models work](../language-models/how-language-models-work.md).
- **Last reviewed:** 2026-10-08; title, creator, duration, description, and chapter list checked.

The progression connects language-model basics, learned representations, evidence from inspecting models, factual mistakes, and reinforcement learning. It provides a useful frame for asking what a model contributes to an agent. Follow it with [How agents work](how-agents-work.md) to connect those capabilities to the runtime, tools, environment, and feedback loop that make up an agent system.

Selected entry points from the creator's chapter list:

| Start at | Topic |
| --- | --- |
| [2:01](https://www.youtube.com/watch?v=XXkL64o0XAs&t=121s) | Language-model basics. |
| [3:55](https://www.youtube.com/watch?v=XXkL64o0XAs&t=235s) | The argument connecting prediction to a model of the world. |
| [8:04](https://www.youtube.com/watch?v=XXkL64o0XAs&t=484s) | Evidence from inspecting models' internal representations. |
| [9:56](https://www.youtube.com/watch?v=XXkL64o0XAs&t=596s) | Factual errors and invented answers. |
| [11:45](https://www.youtube.com/watch?v=XXkL64o0XAs&t=705s) | Reinforcement learning and the development of skills. |

## Further reading

These official documentation sources provide concrete API and coding-agent implementations of the shared concepts. The function-calling guide is most useful to readers familiar with APIs.

| Material | Why read it |
| --- | --- |
| [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) | A concrete account of a coding agent’s loop, tools, and context. |
| [Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform) | The separation between models, harnesses, and application integrations. |
| [Function calling](https://developers.openai.com/api/docs/guides/function-calling) | The application/model exchange behind tool execution. |

## Related topics

- [Context and memory](../context-and-memory/README.md)
- [Tool use and integrations](../tool-use-and-integrations/README.md)
- [All foundations](../README.md)

## Resource annotation credit

**Greg Van Aken: September 15, 2026**

> AI Use Disclosure: Codex was used to research, organize, and draft this guide.

The date above records the original annotations. Product details and repository contents can change.
