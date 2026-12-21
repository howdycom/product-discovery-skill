# Product Discovery Skill

An agent skill for turning a product idea or key result into a one-page discovery brief. It helps you define the business outcome, find the people and evidence that can clarify the problem, and decide what to investigate next.

## Install

From the project where you want to use the skill, run the command for your client.

| Client                   | Command                                                                                              | Invoke               |
| ------------------------ | ---------------------------------------------------------------------------------------------------- | -------------------- |
| Codex                    | `git clone https://github.com/howdycom/product-discovery-skill.git .agents/skills/product-discovery` | `$product-discovery` |
| Claude Code              | `git clone https://github.com/howdycom/product-discovery-skill.git .claude/skills/product-discovery` | `/product-discovery` |
| Grok Build terminal      | `git clone https://github.com/howdycom/product-discovery-skill.git .grok/skills/product-discovery`   | `/product-discovery` |
| Grok Build Agents Window | `git clone https://github.com/howdycom/product-discovery-skill.git .agents/skills/product-discovery` | `/product-discovery` |

For an existing skill directory, copy [`SKILL.md`](SKILL.md) into it. Start a new session in the project after installing.

[Claude Code skill discovery](https://code.claude.com/docs/en/skills) · [Grok Build skill discovery](https://docs.grok.com/build/agents-window/skills)

## Example

Invoke the skill and give it a discovery question.

> Draft a discovery brief for reducing the time it takes a new customer to get their first useful result. Explain why customers care, what else could explain the delay, and what evidence would connect it to our key result.

The workflow follows Matt LeMay’s one-page or one-hour rule. Share the draft for feedback as soon as you reach either limit.
