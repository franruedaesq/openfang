# Communication Channels: Connecting to the World

Agents are useless if they can't talk to you. The `openfang-channels` crate provides the connectivity layer that allows agents to live where you work.

## The Problem: Platform Fragmentation

Every messaging platform has a different API, different rate limits, and different formatting rules.
-   **Slack**: Uses specific JSON blocks for rich text.
-   **Telegram**: Uses a Bot API with MarkdownV2.
-   **Email**: Uses SMTP/IMAP and HTML.
-   **Discord**: Uses Gateway Intents and Embeds.

If an agent developer had to handle all this, they'd never ship.

## The Solution: Adapters

OpenFang uses an **Adapter Pattern** to abstract these differences. It ships with **40+ built-in adapters**.

### How it Works

1.  **Inbound (User -> Agent)**:
    -   User sends a message on WhatsApp.
    -   The WhatsApp Adapter receives the webhook.
    -   It normalizes the payload into a standard `Message` struct (content, sender_id, timestamp, attachments).
    -   The Kernel routes this `Message` to the agent.

2.  **Processing (Agent)**:
    -   The agent thinks and generates a response in standard Markdown.
    -   The agent calls `send_message(content)`.

3.  **Outbound (Agent -> User)**:
    -   The Kernel passes the response to the WhatsApp Adapter.
    -   The Adapter converts the Markdown into WhatsApp-compatible text (e.g., converting `**bold**` to `*bold*`).
    -   It handles API rate limits (e.g., waiting if too many messages are sent).
    -   It sends the message.

## Supported Channels

-   **Instant Messaging**: WhatsApp, Telegram, Signal, Facebook Messenger.
-   **Workplace Chat**: Slack, Microsoft Teams, Discord, Mattermost, Google Chat.
-   **Email**: SMTP/IMAP (works with Gmail, Outlook, etc.).
-   **Social**: Twitter/X (via API), LinkedIn, Reddit.
-   **Technical**: Webhooks, Matrix, IRC.

## Mental Model: The Universal Translator

Think of the Channels layer as a **Universal Translator** or a **Switchboard**.

-   **The Agent speaks one language**: "Standard OpenFang Markdown."
-   **The World speaks many languages**: JSON blocks, HTML, proprietary APIs.
-   **The Adapter translates**: It ensures that an agent's table looks good in Email (HTML table) and readable in Slack (text block), without the agent knowing which one it's using.

### Why this matters
This decouples *logic* from *delivery*. You can build a "Lead Generator" agent once and deploy it to Slack for your team, Telegram for yourself, or Email for your boss, just by changing a config line.
