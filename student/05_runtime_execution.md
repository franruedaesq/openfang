# Runtime Execution: The Muscle of the OS

The `openfang-runtime` crate is where the "thinking" and "doing" happen. While the Kernel decides *what* runs, the Runtime handles *how* it runs.

## Core Mechanisms

### 1. The Agent Loop (`agent_loop.rs`)
This is the heartbeat of an active agent. It implements the **OODA Loop** (Observe, Orient, Decide, Act).
-   **Step 1: Context Assembly**: Gather conversation history, system prompts, skills, and memory.
-   **Step 2: LLM Inference**: Send the prompt to the `llm_driver` and wait for a response.
-   **Step 3: Response Parsing**: Decode the LLM's output. Is it text? A tool call? A thought?
-   **Step 4: Execution**: If it's a tool call, run it. If it's a message, send it.
-   **Step 5: Recursion**: Feed the result back into the context and repeat.

### 2. LLM Drivers (`llm_driver.rs`)
OpenFang supports 27+ providers (OpenAI, Anthropic, Gemini, Local Llama, etc.). The driver layer abstracts these differences.
-   **Unified Interface**: The agent code doesn't care if it's talking to GPT-4 or Llama 3. The driver handles API keys, endpoints, and JSON schemas.
-   **Streaming**: Supports real-time token streaming for responsive UIs.
-   **Fallback**: Can automatically switch models if the primary provider is down.

### 3. Tool Execution & Sandboxing
Tools are the hands of the agent. But giving an AI access to your computer is dangerous.
-   **Sandbox (`sandbox.rs`)**: Tools run in isolated environments.
    -   **WASM**: Lightweight, fast, memory-safe isolation for pure logic.
    -   **Docker / Subprocess**: Heavier isolation for tools needing OS-level access (like `curl` or `ffmpeg`), strictly controlled via `docker_sandbox.rs` or restricted subprocesses.
-   **Loop Guard (`loop_guard.rs`)**: Detects if an agent is stuck in a repetitive loop (e.g., trying the same failing search 10 times) and intervenes.

### 4. Context Management
LLMs have limited memory (context window).
-   **Budgeting (`context_budget.rs`)**: Intelligently summarizes or truncates old messages to stay within token limits.
-   **Session Repair (`session_repair.rs`)**: Detects and fixes corrupted conversation histories that might confuse the model.

## Mental Model: The Universal Translator & Worker

Think of the Runtime as a **Universal Translator and Worker**.

-   **Input**: "I need to find leads." (High-level Intent)
-   **Translation**:
    1.  Context Builder: "Here is the history and the tools available."
    2.  LLM Driver: "Translate this to OpenAI API format."
    3.  LLM: "Call function `web_search('leads')`."
    4.  Tool Runner: "Execute `web_search` safely in the sandbox."
-   **Output**: "Here are the search results." (Concrete Action)

### Why this matters
The Runtime ensures that the agent's thoughts are translated into safe, effective actions. It handles the gritty details of API compatibility, error handling, and security isolation, allowing the agent developer to focus on *logic* rather than *plumbing*.
