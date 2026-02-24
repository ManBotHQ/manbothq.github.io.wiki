# Welcome to the 🧬 ManBot Wiki

ManBot is a locally-hosted, multi-agent AI platform designed for heavy-duty research and task execution. This wiki serves as the primary technical documentation for users, developers, and contributors.

---

## 🚀 Quick Start
*   **[Getting Started](Getting-Started)**: Install ManBot, set up dependencies (Node.js, Ollama), and run your first agent.
*   **[Deployment Guide](Deployment-Guide)**: How to deploy ManBot as a persistent service.

## 🏗 Architecture & Design
*   **[System Architecture](Architecture)**: Understanding the Orchestrator, Planner, and Executor loop.
*   **[Capability Graph (DAG)](Capability-Graph)**: How ManBot decomposes complex goals into executable tasks.
*   **[IPC Protocol](IPC-Protocol)**: Details on the Zod-validated JSONL communication layer.

## 🛠 Features & Capabilities
*   **[File Processing](File-Processing)**: Local OCR (Vision), Audio transcription (Whisper), and document chunking.
*   **[Reminder System](Reminder-System)**: Natural language scheduling for recurring tasks.
*   **[Tools & Skills](Tools)**: Using the Browser, Shell, and Filesystem skills.
*   **[RAG Service](Memory)**: Local semantic search and session-scoped memory.
*   **[Monitoring Dashboard](Monitoring-Dashboard)**: Real-time tracking of tasks and system stats.

## 🧩 Skills System
*   **[Official Skills Repository](https://github.com/ManBotHQ/manbot-skills)**: External repository for community-built skills.
*   **[About Skills](Skills)**: Understanding the difference between Skills and Tools.
*   **[Adding Skills](Adding-Skills)**: Guide on how to build and register new capabilities.
*   **[API Reference](API-Reference)**: Documentation for internal service envelopes.

---

> [!NOTE]
> ManBot is focused on **Privacy by Design**. All reasoning, search, and tool execution happen 100% locally on your machine.
