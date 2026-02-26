# Architecture & Design Principles

OpenFang's architecture is guided by a few core principles that differentiate it from typical Python-based AI frameworks.

## 1. Modular Monolith

Instead of a distributed microservices architecture (which adds complexity) or a spaghetti-code script (which is unmaintainable), OpenFang uses a **Modular Monolith** approach.

-   **Modular**: The code is split into 14 distinct crates (packages) with clear boundaries and responsibilities (e.g., `openfang-kernel`, `openfang-runtime`, `openfang-memory`). This enforces separation of concerns.
-   **Monolith**: The entire system compiles into a **single ~32MB binary**. This makes deployment trivial: `curl | sh` and run. No Docker containers to orchestrate, no complex dependency chains.

## 2. Safety First (Rust)

The choice of **Rust** is foundational.

-   **Memory Safety**: Rust prevents entire classes of bugs (null pointer dereferences, buffer overflows, data races) at compile time. This is critical for a system that runs 24/7 autonomously.
-   **Strict Type System**: The compiler forces developers to handle errors and edge cases explicitly. There are no "runtime surprises" where an agent crashes because a variable was undefined.
-   **Concurrency**: Rust's ownership model allows for fearless concurrency, enabling thousands of agents to run in parallel without race conditions.

## 3. Defense in Depth

Security is not an add-on; it's baked into every layer.

-   **Principle of Least Privilege**: Agents only get the tools they explicitly request in their manifest.
-   **Sandboxing**: Untrusted code (skills, tools) runs in WebAssembly (WASM) or restricted subprocesses, ensuring a compromised tool cannot take down the host system.
-   **Audit Trails**: Every action is logged in a tamper-evident Merkle Hash-Chain, providing a cryptographic proof of what happened.

## 4. Separation of Concerns: Kernel vs. Runtime

The architecture clearly separates **orchestration** from **execution**.

-   **The Kernel**: Manages *policy*. It decides *who* runs, *when*, and with *what resources*. It is the "Brain" or "Manager".
-   **The Runtime**: Manages *mechanism*. It executes the actions, calls the LLMs, and runs the tools. It is the "Muscle" or "Worker".

This separation ensures that if an agent crashes (Runtime issue), it doesn't take down the scheduler or the API (Kernel responsibility).

## Mental Model: The Reliable Engine

Think of OpenFang as a **High-Performance Engine**.

| Feature | Python Script | OpenFang (Rust Engine) |
| :--- | :--- | :--- |
| **Reliability** | Prone to runtime errors | Compile-time guarantees |
| **Speed** | Interpreted, slower | Compiled, native speed |
| **Deployment** | `pip install -r requirements.txt` (fragile) | Single Binary (robust) |
| **Scalability** | Single-threaded (GIL) | Multi-threaded, async |

### Why this matters
For hobby projects, a Python script is fine. for an *Operating System* that businesses rely on to run autonomous workflows 24/7, you need the reliability and performance of a systems language like Rust and a structured architecture like a Modular Monolith.
