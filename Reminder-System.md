ManBot allows you to schedule one-time or recurring reminders using natural language.

## Usage

You can simply tell the bot what to remind you about:

- **One-time**: *"Remind me in 5 minutes to check the oven"* or *"Remind me tomorrow at 3pm to call John"*.
- **Recurring**: *"Remind me every Monday at 10am about the team meeting"*.

## How it Works

1. **NLP Extraction**: When you ask for a reminder, the Planner uses an LLM to extract the time expression and the reminder text.
2. **Cron Scheduling**: The internal `cron-manager` service converts the natural language time into a standard cron expression (or a specific date/time).
3. **Storage**: Reminders are persisted in a local SQLite database (`data/cron.sqlite`).
4. **Trigger**: When the time is reached, the `cron-manager` emits an event, which the Orchestrator routes back to the user via Telegram.

## Commands

- `/reminders` — List all active reminders.
- `/cancel_reminder <id>` — Delete a specific reminder by its ID.