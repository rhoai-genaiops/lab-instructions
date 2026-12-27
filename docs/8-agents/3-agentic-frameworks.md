# Agentic Frameworks: LangGraph

## From Scratch to Production

You just built a ReAct agent from scratch, complete with manual parsing, loop management, state handling, and error recovery. That's the hard way and has a lot of boilerplate code! But now you understand *how* agents work under the hood.

In production, nobody builds agents from scratch. Instead, we use **agentic frameworks** that handle all that complexity for us.  
Agentic frameworks abstract away so you can focus on **what** your agent should do, not **how** it does it.

## Popular Agentic Frameworks

There are multiple agentic frameworks available, amongst them are:

- **LangGraph**: Production-grade graph-based agent framework (by LangChain)
- **CrewAI**: Multi-agent collaboration framework
- **AutoGen**: Microsoft's multi-agent conversation framework
- **Haystack**: End-to-end LLM orchestration

Today we'll use **LangGraph** because it's powerful yet approachable, and it works with any model served through an OpenAI-compatible endpoint - like our Llama 3.2 on OpenShift AI.

## The Use Case

We'll build a **knowledge-based chatbot** that can:
1. Search documents for information (RAG)
2. Schedule meetings with professors if it can't answer the question

This requires the agent to reason about when to search vs. when to schedule - perfect for demonstrating LangGraph's simplicity!

## How the Agent Gets Its Tools

Our agent needs two kinds of tools:

- **Python tools** we write ourselves, like searching the knowledge base in Milvus or looking up professors
- **MCP tools** from the calendar MCP server you used in the previous notebooks

In the ReAct notebook, you wrote a wrapper for every MCP tool by hand. This time, the **LangChain MCP Adapters** do it for us: they connect to the MCP server, discover all the tools it exposes (`create_event`, `get_upcoming_events`, `search_events`...) and turn each one into a regular LangGraph tool. Add a new tool to the MCP server, and the agent picks it up next time it starts - no code change.

The model itself doesn't need anything special: vLLM serves Llama 3.2 with **tool calling** enabled, so LangGraph sends the tool definitions with each request through the standard OpenAI-compatible Chat Completions API, and the model answers with the tool it wants to call.

## Let's Build It!

Ready to see how much easier this gets? You'll build the same agentic capabilities with **~70% less code**. Just clean, declarative agent definitions.  
Go to your workbench and open **`experiments/8-agents/4-langgraph-agents.ipynb`**