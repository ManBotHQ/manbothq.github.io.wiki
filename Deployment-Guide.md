ManBot is designed to run as a persistent local service.

## Prerequisites
- **Node.js**: >= 20
- **Ollama**: Running locally and accessible via configured `baseUrl`.
- **Playwright**: Browsers installed via `npx playwright install chromium`.

## PM2 Deployment (Recommended)
For production-like stability on a local machine or server, we recommend using [PM2](https://pm2.keymetrics.io/).

1. **Install PM2**:
   ```bash
   npm install -g pm2
   ```

2. **Start the Orchestrator**:
   ```bash
   pm2 start "npm run start:orchestrator" --name manbot
   ```

3. **Enable Startup**:
   To ensure ManBot restarts after a system reboot:
   ```bash
   pm2 startup
   pm2 save
   ```

## Development Run
If you are developing or testing, you can use the built-in scripts:

```bash
# Clean start (build + run)
npm run build && npm run start:orchestrator

# Hot-reload development (TypeScript execution)
npm run dev:orchestrator
```

## Troubleshooting
- **Logs**: Active logs are stored in `logs/events.log`. Use `pm2 logs manbot` to see real-time output.
- **VRAM**: If models load slowly, check your VRAM usage with `ollama ps`.
- **Zombies**: If child processes hang, you can kill them all using `pkill -f manbot`.
