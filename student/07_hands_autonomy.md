# Hands: Autonomous Capability Packages

"Hands" are OpenFang's core innovation. While most AI frameworks give you a blank slate "chatbot," OpenFang ships with **Hands**—pre-built, autonomous agents designed to do specific jobs.

## What is a Hand?

A Hand is a self-contained "employee" that you can hire (activate). It comes with:
1.  **Job Description (`HAND.toml`)**: Defines what it does, what tools it needs, and how much it costs to run.
2.  **Playbook (System Prompt)**: A rigorous, multi-step procedure for executing tasks. Not "You are helpful," but "Step 1: Search X. Step 2: Verify Y. Step 3: Format Z."
3.  **Knowledge Base (`SKILL.md`)**: Injected domain expertise (e.g., "How to qualify a sales lead" or "Video editing best practices").
4.  **Guardrails**: Specific safety checks (e.g., "Require approval before posting to Twitter").

## Examples of Hands

-   **The Lead Hand**: Wakes up every morning, searches for companies matching your Ideal Customer Profile (ICP), enriches the data, scores them, and adds them to your CRM.
-   **The Clip Hand**: Watches a YouTube channel. When a new video drops, it downloads it, finds the viral moments, cuts them into vertical shorts, adds captions, and posts them to TikTok/Shorts.
-   **The Researcher Hand**: Takes a topic, searches multiple sources, cross-references facts, evaluates credibility, and writes a cited report.
-   **The Browser Hand**: Can navigate complex websites, fill out forms, and extract data that simple scrapers miss.

## Autonomy vs. Automation

-   **Automation (Scripts)**: "If A, then B." Rigid. Breaks easily.
-   **Autonomy (Hands)**: "Goal: Increase leads by 10%." The Hand figures out *how*. It might search LinkedIn today, Crunchbase tomorrow. If one path fails, it tries another.

## Mental Model: The Digital Employee

Think of Hands as **Digital Employees** or **Specialist Contractors**.

| Aspect | Generic AI Assistant | OpenFang Hand |
| :--- | :--- | :--- |
| **Interaction** | You prompt it: "Do this." | It notifies you: "I did this." |
| **Schedule** | Reactive (waits for you) | Proactive (runs on cron) |
| **Scope** | Generalist (Jack of all trades) | Specialist (Master of one) |
| **Reliability** | Hallucinates often | Grounded in `SKILL.md` procedures |
| **Tooling** | Maybe has web search | Has specific, optimized toolset |

### Why this matters
Most people don't want to chat with an AI all day. They want the work *done*. Hands shift the paradigm from "Chat with AI" to "Manage AI Workers." You set the strategy; the Hands execute the tactics.
