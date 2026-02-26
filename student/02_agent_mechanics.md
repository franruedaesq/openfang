# How Agents Work & Connect

In OpenFang, an agent is not just a function call to an LLM. It is a persistent entity with identity, memory, and agency. This document explains how agents operate and communicate.

## The Agent Lifecycle

Agents follow a structured lifecycle managed by the Kernel.

### 1. Definition (`agent.toml` / `HAND.toml`)
Every agent starts with a manifest. This file defines:
- **Identity**: Name, description, author.
- **Model**: Which LLM to use (e.g., Llama 3, GPT-4).
- **Resources**: Token limits, budget.
- **Capabilities**: Allowed tools (e.g., `file_read`, `web_search`).
- **System Prompt**: The "personality" and instructions.

### 2. Initialization
When an agent is spawned:
- The Kernel allocates memory (context window + vector store).
- It loads the System Prompt and injects any required Skills (`SKILL.md`).
- It establishes connections to requested Channels.

### 3. The Execution Loop (The "OODA" Loop)
Once active, the agent enters a continuous loop:
1.  **Observe**: Read incoming messages (from users, other agents, or tools).
2.  **Orient**: Retrieve relevant memories and context.
3.  **Decide**: Use the LLM to determine the next action (reply, call a tool, or wait).
4.  **Act**: Execute the tool or send the message.
    *   *If a tool is called*: The Kernel validates permissions, runs the tool (sandboxed), and feeds the output back to "Observe".
    *   *If a message is sent*: The Kernel routes it to the appropriate Channel.

### 4. Persistence & Shutdown
Agents are stateful.
- **Short-term Memory**: The current conversation context.
- **Long-term Memory**: Important facts stored in the Vector Database (SQLite + Embeddings).
- **Graceful Shutdown**: When stopped, the agent saves its state so it can resume later without amnesia.

## Connecting to the World

Agents are not isolated. They connect to:

### 1. The Outside World (Channels)
Agents communicate with humans via **Channel Adapters**.
- **Platform Agnostic**: An agent doesn't know if it's talking on Telegram, Slack, or Email. The Adapter handles the protocol specifics.
- **Normalization**: All inputs are converted to a standard `Message` format. All outputs are formatted by the Adapter for the specific platform.

### 2. The Internal World (A2A - Agent to Agent)
Agents can talk to each other.
- **Delegation**: A "Manager" agent can task a "Researcher" agent.
- **Collaboration**: Multiple agents can work on a shared problem.
- **Event Bus**: Agents can subscribe to system events (e.g., "New Lead Found") and react automatically.

## Mental Model: The Autonomous Employee

Think of an agent not as a script, but as a **Digital Employee**.

| Concept | Script / Chatbot | OpenFang Agent |
| :--- | :--- | :--- |
| **Trigger** | User types a message | Schedule, Event, or User Message |
| **Memory** | Session-based (lost on refresh) | Persistent (Database + Vector Store) |
| **Tools** | Hardcoded function calls | Dynamic Tool Use with Permissions |
| **Identity** | "You are a helpful assistant" | Specific Role ("Lead Gen Specialist") |
| **Scope** | Reactive (Reply only) | Proactive (Can initiate actions) |

### Key Takeaway
Agents in OpenFang are *processes* that run indefinitely (or on schedule), maintain state, and interact with the world through defined interfaces. They are designed to be autonomous, meaning they can pursue goals without constant human intervention.
