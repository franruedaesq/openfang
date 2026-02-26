# Developer Mental Models: Building on OpenFang

When you start developing on OpenFang, you need to shift your mental models. You are no longer writing a Python script that runs, does a thing, and exits. You are building components for an **Agent Operating System**.

## 1. The "Agent as a Service" Model

**Old Way (Scripting)**:
-   You write a `main.py` with a `while True` loop.
-   You handle exceptions, retries, and sleep timers.
-   If the script crashes, you restart it manually.

**OpenFang Way**:
-   You define a **Manifest** (`agent.toml`) and a **System Prompt**.
-   The **Kernel** manages the loop, the schedule, and the retries.
-   **Mental Shift**: You are not the orchestrator; you are the *architect*. You design the agent's brain, and the OS runs the body.

## 2. The "Tool as an API" Model

**Old Way (Chatbot)**:
-   You tell the LLM "Please output JSON."
-   You write regex to parse the response.
-   It breaks 20% of the time.

**OpenFang Way**:
-   You define a **Tool Schema** (Rust struct or JSON Schema).
-   The **Runtime** guarantees that your tool receives valid, typed input.
-   **Mental Shift**: Treat tools like **API Endpoints**. The LLM is just a client calling your API.

## 3. The "Persistent State" Model

**Old Way (Session)**:
-   You store conversation history in a Python list `messages = []`.
-   If the server restarts, the memory is gone.

**OpenFang Way**:
-   The **Kernel** automatically persists state to SQLite.
-   Long-term facts go into the **Vector Store**.
-   **Mental Shift**: Assume your agent has **Amnesia Protection**. It wakes up knowing everything that happened before.

## 4. The "Sandboxed Execution" Model

**Old Way (Local)**:
-   Your script can read any file on your laptop.
-   It can `import os` and delete `system32`.

**OpenFang Way**:
-   Your agent runs in a **Prison**.
-   It can only touch what you explicitly allow in `capabilities`.
-   **Mental Shift**: Code with **Least Privilege**. Ask for permission, don't assume forgiveness.

## Summary

Building on OpenFang is like writing an app for iOS vs. writing a bash script.
-   **Bash Script**: Quick, dirty, fragile, unlimited power.
-   **iOS App**: Structured, safe, sandboxed, managed lifecycle.

OpenFang forces you into the "iOS App" structure, which feels restrictive at first but enables you to build robust, scalable agents that don't break in production.
