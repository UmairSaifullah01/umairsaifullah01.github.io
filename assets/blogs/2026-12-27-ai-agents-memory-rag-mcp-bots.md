AI is becoming a bigger part of how software is built, but a lot of the terminology gets mixed up. An AI agent is not simply a chatbot. Memory is not the same as RAG. MCP is not an AI model.

A useful way to understand these concepts is to imagine building an AI assistant for a Unity puzzle game. Rather than asking it to generate a piece of code, we want it to investigate a bug, understand our project's rules, use the right tools and return a result we can verify.

## 1. AI Agents — the decision-making layer

An AI agent is a system that uses a model, instructions and available tools to work toward a goal. Its application runtime can repeat a cycle: choose a next step, invoke a tool, inspect the result, then decide whether to continue or stop.

![Agent loop from plan through action and observation to verification](../../assets/images/ai-foundations-agents.svg)

**Game development example:** A level fails when its last puzzle piece is removed. An agent could inspect relevant C# scripts, read test output, identify a likely cause, prepare a small fix and run the affected tests. The developer reviews the change before it is merged.

The important distinction is that an agent can adapt its next action to what happened. A predefined pipeline runs the steps it was given. Both are useful; not every problem needs an agent.

## 2. Memory — carrying context forward

Memory lets an AI application keep relevant information across steps or conversations. It is typically managed outside the model itself.

- **Working memory:** the current request, latest tool results and decisions.
- **Persistent memory:** selected information retained for future sessions, such as project preferences, known constraints and approved decisions.

![Short-term working context and persistent project memory](../../assets/images/ai-foundations-memory.svg)

**Example:** A developer prefers Unity 2022.3 LTS, MVVM for UI and ScriptableObjects for configuration. Instead of asking again for each feature, the application can retrieve those preferences and build them into the request.

Good memory should be editable, permission-aware and able to expire. Saving information does not mean the model has learned it through training.

## 3. RAG — retrieving reliable knowledge

Retrieval-Augmented Generation (RAG) retrieves relevant information from a knowledge source and supplies it to a model when generating a response.

A typical implementation splits documents into searchable sections, indexes them, retrieves matching sections at query time and passes those results into the model. Search may use keywords, embeddings or a combination of both.

![RAG pipeline from question to retrieval, source evidence and grounded answer](../../assets/images/ai-foundations-rag.svg)

**Example:** A designer asks, “What are the rules for ice obstacles?” The system retrieves the relevant passage from the latest game design document and answers with a reference to that version. The model is grounded in the actual specification rather than guessing from general puzzle-game knowledge.

RAG is a retrieval technique, not a guarantee of correctness. If the source is missing, outdated or irrelevant, the answer can still be wrong.

Memory and RAG can overlap: persistent memories can themselves be searched using retrieval. The difference is their purpose. Memory preserves useful context; RAG fetches supporting evidence at the moment it is needed.

## 4. MCP — connecting AI with external tools

Model Context Protocol (MCP) is an open standard through which AI applications can interact with external capabilities. An MCP host manages clients that connect to servers. Servers can expose tools, resources and prompts.

![An AI host and MCP client connect to a Unity bridge, which invokes allowed editor operations](../../assets/images/ai-foundations-mcp.svg)

**Example:** Imagine a Unity MCP server exposing `list_scene_objects`, `read_level_config` and `validate_level`. An AI agent can discover these structured capabilities, invoke the ones it needs and receive their results. A separate design-tool server could provide access to UI assets or design frames.

MCP is an interface, not an agent, memory database or permission system by itself. The host and server still need authentication, input validation and appropriate approval rules. Start with read-only operations and add write access only where it is necessary.

## 5. Bots — the interface users interact with

A bot is an automated application that may respond to events, messages or commands. Some bots use fixed rules. Others connect their interface to an AI model or agent.

![Comparison of a command-driven bot and a conversational agent-powered bot](../../assets/images/ai-foundations-bots.svg)

**Example:** A Telegram bot that responds to `/build-status` can retrieve the latest build status without AI. If a developer asks, “Why did today's Android build fail?”, the same bot could route that request to an agent that retrieves relevant logs and reports its findings.

The bot handles the conversation and delivery. The agent, if present, handles the goal-directed workflow.

## How they all work together

Imagine sending a message to a game development assistant: “Investigate why level 25 fails after using the shuffle booster.”

1. **Bot** receives the request from the developer.
2. **Agent** chooses the investigation steps.
3. **Memory** supplies project constraints and earlier decisions.
4. **RAG** retrieves booster rules, relevant documentation and known issues.
5. **MCP** provides controlled access to editor and testing tools.
6. **Agent** checks the evidence, reports the result and asks for approval before applying risky changes.

A good architecture keeps these responsibilities separate. Begin with one useful workflow, observable results and limited tool access. Add more autonomy only when the system consistently handles the simple version correctly.

## Further reading

- [OpenAI Agents SDK: agent concepts](https://openai.github.io/openai-agents-python/agents/) and [sessions](https://openai.github.io/openai-agents-python/beta/sessions/)
- [Retrieval-Augmented Generation — original research paper](https://arxiv.org/abs/2005.11401)
- [Model Context Protocol — official introduction](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
- [Telegram Bot Platform — developer introduction](https://core.telegram.org/bots)

*Illustrations and scenarios are conceptual examples, not claims about a deployed system.*
