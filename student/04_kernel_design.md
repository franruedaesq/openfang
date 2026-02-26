# Kernel Design: The Brain of the OS

The `openfang-kernel` crate is the central nervous system of OpenFang. It is responsible for orchestration, policy enforcement, and resource management.

## Core Responsibilities

### 1. Orchestration & Lifecycle
The Kernel manages the birth, life, and death of every agent.
-   **Spawning**: Allocating resources and initializing context.
-   **Scheduling**: Using `cron.rs` to wake up agents at specific times (e.g., "Daily Lead Gen").
-   **Supervision**: Monitoring agent health via `supervisor.rs` and restarting failed processes.

### 2. Resource Management (Metering)
To prevent runaway costs or infinite loops, the Kernel tracks resource usage via `metering.rs`.
-   **Token Budget**: Enforces limits on LLM tokens per hour/day.
-   **Compute Fuel**: Limits CPU time for sandboxed tools.
-   **Storage Quotas**: Manages vector store size.

### 3. Permission System (Capabilities)
The Kernel acts as the gatekeeper for all actions.
-   **Capability Checks**: Before an agent can read a file or access the network, the Kernel verifies its manifest permissions in `capabilities.rs`.
-   **Human-in-the-Loop**: The `approval.rs` module handles requests that require human sign-off (e.g., spending money or posting to social media).

### 4. Event Bus
The `event_bus.rs` module allows for asynchronous communication.
-   **Triggers**: External events (Webhooks, Channel messages) trigger agent actions.
-   **Broadcasting**: System events (e.g., "Backup Complete") are broadcast to interested agents.

## Key Modules

-   `registry.rs`: The "phonebook" of all installed agents and their current status.
-   `workflow.rs`: Manages multi-step, stateful workflows that persist across restarts.
-   `auth.rs`: Handles user authentication and API key management.
-   `heartbeat.rs`: Ensures the system is alive and responsive.

## Mental Model: The Air Traffic Controller

Think of the Kernel as an **Air Traffic Controller**.

-   **Agents are Planes**: They have a destination (goal) and passengers (context).
-   **Runtime is the Pilot**: It flies the plane.
-   **Kernel is the Tower**:
    -   It tells the plane *when* it can take off (Scheduling).
    -   It ensures the plane has enough fuel (Resource Management).
    -   It prevents collisions (Concurrency/Locking).
    -   It denies entry to restricted airspace (Permissions).

### Why this matters
Without a strong Kernel, you just have a collection of scripts. The Kernel turns that collection into a managed, safe, and observable system. It ensures that one rogue agent cannot crash the entire OS or drain your bank account.
