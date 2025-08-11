# Slack Connector — Local Simulator

A self-contained HTML/JS demo app that simulates connecting to a Slack workspace, sending messages immediately, and scheduling them for future delivery.  


---

## 🚀 Features

- **Workspace Connection (Simulated)**
  - Prompt for a workspace name to “connect”.
  - Generates simulated access & refresh tokens.
  - Access token lasts ~60 seconds, then auto-refreshes.

- **Message Composer**
  - Choose a Slack-style channel from a dropdown.
  - Write multiline messages.
  - Send immediately or schedule for later.

- **Scheduling**
  - Pick a local date/time for delivery.
  - Scheduler checks every 6 seconds for due messages.
  - Cancel pending scheduled messages.

- **Sent Log**
  - Shows all sent messages with channel, time, and masked token.

- **Persistent Storage**
  - Saves connection info, scheduled messages, and sent log in `localStorage`.


