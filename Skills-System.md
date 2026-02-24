Skills are the high-level capabilities of ManBot. Unlike generic tools, skills are comprehensive guides and specialized prompts that tell the agent *how* to use tools to achieve specific goals efficiently.

## Official Skills Repository

The official collection of ManBot skills can be found at:
👉 **[ManBotHQ/manbot-skills](https://github.com/ManBotHQ/manbot-skills)**

## Core Skills

ManBot comes with several pre-configured skills:

| Skill | Role | Description |
| :--- | :--- | :--- |
| **Research** | PRIMARY SEARCH | Multi-step deep web research using `lynx` and DuckDuckGo. |
| **Apple Notes** | EXCLUSIVE | The sole interface for managing notes via the `memo` CLI. |
| **Reminder** | SCHEDULING | Interfaces with the `cron-manager` to set timed alerts. |
| **Weather** | MANDATORY | Specialized skill for weather inquiries. |
| **Email** | GMAIL | Interaction with Google Mail services. |

## Skills vs. Tools
> [!IMPORTANT]
> **Skills have priority over tools.** If a skill is available for a task (e.g., searching for news), the agent is instructed to use the skill instead of a raw tool (like `http_search`).

Skills provide "Chain of Thought" and "Strategy" instructions that raw tools lack, ensuring higher reliability for complex operations.