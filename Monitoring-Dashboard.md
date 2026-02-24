ManBot includes a real-time, Notion-style internal dashboard for tracking system health and agent reasoning.

## Features

- **Task Analytics**: Overview of completed, failed, and pending tasks.
- **System Memory**: Live count of documents in RAG and active schedules in the Cron service.
- **Live Event Pipeline**: A streaming feed of internal "intelligence events" from the logs.
- **Dark/Light Mode**: Automatic theme switching based on OS preferences.

## Accessing the Dashboard

The dashboard service starts automatically with the Orchestrator. By default, it is available at:

**`http://localhost:3001`**

## Technical Implementation

- **Backend**: The `dashboard-service.ts` provides a REST API and serves static assets.
- **Frontend**: A vanilla JS/CSS application located in `src/services/dashboard/`.
- **Logs**: The dashboard tail-reads the `logs/events.log` file to provide real-time updates without polling the entire database.