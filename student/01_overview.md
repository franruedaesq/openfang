# OpenFang Project Overview

## What is OpenFang?

OpenFang defines itself as an **Agent Operating System**. This is a critical distinction from being just a "framework" or a "library". An OS manages resources, provides security, and orchestrates processes. OpenFang does exactly this for autonomous AI agents.

Unlike traditional frameworks where you write scripts that *call* an LLM, OpenFang provides a runtime environment where agents *live* and *work*. It handles the "boring" but critical parts: scheduling, memory management, tool execution, sandboxing, and connectivity.

## Core Components

The architecture is built around a modular monolith design in Rust, consisting of several key subsystems:

### 1. The Kernel (`openfang-kernel`)
The brain of the system. It is responsible for:
- **Orchestration**: Deciding which agent runs when.
- **Resource Management**: Tracking "fuel" (LLM tokens, compute) to prevent runaway costs.
- **Scheduling**: Running agents on cron schedules (e.g., "every morning at 6 AM").
- **Permissions**: Enforcing what tools an agent is allowed to use.

### 2. The Runtime (`openfang-runtime`)
The muscle of the system. It executes the agents:
- **Agent Loop**: The "Think-Act-Observe" loop that drives agent behavior.
- **LLM Drivers**: Unified interface for 27+ providers (OpenAI, Anthropic, etc.).
- **Sandboxing**: Executing untrusted code (tools) safely in WASM or isolated processes.
- **Tool Runner**: Managing the execution of capabilities like web searching or file I/O.

### 3. Hands (Autonomous Agents)
"Hands" are pre-packaged, autonomous capability units. They are not just chat bots; they are workers.
- **Autonomy**: They run without user prompting (e.g., a "Lead Generator" that wakes up daily).
- **Structure**: Defined by a manifest (`HAND.toml`) and a specialized System Prompt.
- **Examples**: Researcher, Browser, Social Media Manager.

### 4. Channels (`openfang-channels`)
The nervous system connecting agents to the outside world.
- **Adapters**: 40+ built-in adapters for platforms like WhatsApp, Slack, Telegram, Discord, and Email.
- **Translation**: Normalizes messages from different protocols into a standard format agents understand.

## Mental Model: The OS Analogy

To understand OpenFang, think of it as an Operating System like Linux or Windows, but for AI.

| Concept | Traditional OS (Linux) | Agent OS (OpenFang) |
| :--- | :--- | :--- |
| **Process** | A binary program running | An Agent (Hand) running |
| **CPU Cycles** | Time on the processor | LLM Tokens / Inference Cost |
| **RAM** | System Memory | Context Window / Vector Store |
| **Syscalls** | File read, Network open | Tool Calls (Web Search, File Read) |
| **Security** | User Permissions (chmod) | Capability Gates & Sandboxing |
| **I/O Drivers** | Keyboard, Screen, Network Card | Channel Adapters (Telegram, API) |

### Why this matters
By treating the system as an OS, OpenFang solves the "fragility" problem of AI agents. In a script, if an agent loops or crashes, the script dies. In an OS, the kernel catches the error, restarts the process, or kills it if it consumes too much resources. This stability is essential for "production-grade" autonomy.
