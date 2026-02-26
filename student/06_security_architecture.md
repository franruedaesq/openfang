# Security Architecture: Defense in Depth

Security is the primary differentiator of OpenFang. While other frameworks might have a "sandbox" (often just Docker), OpenFang implements a **16-layer Defense in Depth** strategy.

## The Philosophy: Assume Breach

The architecture assumes that any component *could* be compromised (a rogue tool, a jailbroken LLM, a malicious plugin). Therefore, no single layer is trusted implicitly.

## Key Security Layers

### 1. Isolation (The Sandbox)
-   **WASM Dual-Metered Sandbox**: Most tools run as WebAssembly modules. This provides near-perfect isolation with very low overhead. "Dual-metered" means we track both CPU instructions ("fuel") and memory usage. If a tool runs too long or grabs too much RAM, the Kernel kills it instantly.
-   **Subprocess Sandbox**: For tools that need native binaries (like `ffmpeg`), we use OS-level process isolation with restricted environments (`env_clear()`, `chroot` concepts).

### 2. Auditability (The Black Box)
-   **Merkle Hash-Chain Audit Trail**: Every action taken by an agent is cryptographically linked to the previous one. This creates an immutable ledger. If someone tries to delete a log entry, the hash chain breaks, alerting the system. It's like a blockchain for agent actions.

### 3. Data Protection (Secrets)
-   **Information Flow Taint Tracking**: The system tracks sensitive data (API keys, PII) as it flows through the agent. If "tainted" data tries to leave via an insecure channel (e.g., sending a password to a public chat), the Kernel blocks it.
-   **Secret Zeroization**: `Zeroizing<String>` types ensure that API keys are wiped from memory (overwritten with zeros) the instant they are no longer needed, preventing memory dump attacks.

### 4. Identity & Access (The Gates)
-   **Ed25519 Signed Manifests**: Every agent and skill must be cryptographically signed. The Kernel will refuse to load a modified or unsigned agent.
-   **Capability Gates**: This is Role-Based Access Control (RBAC) for agents. An agent must declare `file_read` in its `agent.toml` to read files. The Kernel enforces this at runtime.

### 5. Network Safety
-   **SSRF Protection**: Server-Side Request Forgery protection prevents agents from accessing internal networks (e.g., `127.0.0.1`, `192.168.x.x`) or cloud metadata endpoints.
-   **OFP Mutual Authentication**: Inter-agent communication is secured with HMAC-SHA256, ensuring that Agent A is really Agent A.

### 6. Operational Safety
-   **Loop Guard**: Detects if an agent is caught in an infinite loop (calling the same tool repeatedly) and breaks the cycle.
-   **Rate Limiting**: GCRA (Generic Cell Rate Algorithm) limits token usage and API calls to prevent cost spikes or DoS attacks.

## Mental Model: The High-Security Facility

Think of OpenFang as a **High-Security Research Facility**.

| Layer | Facility Analogy | OpenFang Implementation |
| :--- | :--- | :--- |
| **Isolation** | Bio-hazard containment labs | WASM Sandbox |
| **Access Control** | ID badges and keycards | Capability Gates & Signed Manifests |
| **Surveillance** | CCTV cameras with timestamp | Merkle Hash-Chain Audit |
| **Contamination** | Geiger counters at exits | Taint Tracking |
| **Emergency** | Automatic fire suppression | Loop Guard & Circuit Breakers |
| **Perimeter** | Electric fences | SSRF Protection & Auth |

### Why this matters
AI Agents are powerful. They can execute code, spend money, and delete files. Without this level of security, deploying autonomous agents is reckless. OpenFang turns "reckless" into "managed risk."
