# 🤓 Extra Credit: Frameworks vs Harnesses

In this chapter you **built** an agent: you picked a framework (LangGraph), gave it tools, wrote a prompt, and wired it into Canopy's backend. But you've probably also used agents you didn't build at all, like coding assistants that read your files, run commands and remember what you asked yesterday. Those are **harnesses**, and it's worth knowing when to reach for which.

## Two ways to get an agent

A **framework** gives you building blocks. You decide what the agent can do and you write the code that puts it together. That's what Canopy does: the student assistant is a LangGraph agent that lives inside our backend, behind an API, with our guardrails, evals and MLflow traces around it.

A **harness** is a ready-made agent runtime. The agent loop, memory, skills, approvals, and often file and shell access come built in. You don't write the agent, you **configure** it: which model to use, which tools (MCP servers) it can reach, and what it's allowed to do. [Hermes Agent](https://github.com/NousResearch/hermes-agent), [OpenClaw](https://openclaw.ai/) and coding assistants like Claude Code are harnesses.

|  | Framework (LangGraph, CrewAI, ...) | Harness (Hermes, OpenClaw, ...) |
|---|---|---|
| **Who owns the agent loop?** | You: it's your code | The harness: you configure it |
| **Adding a capability** (memory, human approval, a new skill) | You write it | Usually a config option or a plugin |
| **Where it runs** | Inside your application (like Canopy's backend) | As its own app: CLI, desktop, or a service |
| **Who uses it** | Your application's users, through your UI and API | Typically one person or team working with the agent directly |
| **Evaluating & observing** | Your evals and traces (MLflow) cover it like any other feature | You depend on what the harness exposes |
| **Security surface** | Only the tools you give it | Often broad by design (files, shell, web), so sandboxing matters |
| **Model needs** | You can keep the loop small enough for a small model | Big system prompts and many tools: they assume a capable model |

Neither is "better". If you're putting an assistant inside a product for thousands of students, you want to own the loop, so a framework is the natural fit. If someone wants a capable personal agent today, a harness gets them there in minutes.

The good news: the MCP Gateway you set up in this chapter works for both. A harness can connect to the same gateway and discover the same `calendar_*` and `weather_*` tools, with configuration only.

## 🧪 Try it yourself

<!-- TODO: hands-on activity (being designed). -->

> 🚧 A short hands-on activity is coming here soon.
