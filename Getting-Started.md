## 📋 Prerequisites
- **Node.js**: Version 20 or higher.
- **Ollama**: For local LLM hosting.
- **Git**: For cloning the repository.

## 🦙 Ollama Setup

Before running ManBot, you must have Ollama installed and the required models pulled.

1.  **Install Ollama**: Download from [ollama.com](https://ollama.com).
2.  **Pull Required Models**:
    ```bash
    ollama pull qwen3:1.7b         # Small model
    ollama pull qwen3:4b           # Medium model
    ollama pull qwen3:8b           # Large model
    ollama pull nomic-embed-text   # Embedding model
    ollama pull glm-ocr:q8_0       # OCR model (optional)
    ```

## ⚙️ Installation & Configuration

1. **Clone the repository**:
   ```bash
   git clone https://github.com/larchanka/manbot.git
   cd manbot
   ```

2. **Setup Configuration**:
   ManBot uses a `config.json` file for core service settings.
   ```bash
   cp config.json.example config.json
   ```
   Open `config.json` to verify the `baseUrl` for Ollama and adjust model names if necessary.

3. **Install dependencies**:
   ```bash
   npm install
   ```

4. **Install Browser Dependencies**:
   The `http_get` tool requires Playwright to handle JavaScript-heavy sites.
   ```bash
   npx playwright install chromium
   ```

5. **Build the project**:
   ```bash
   npm run build
   ```

## ⚙️ Configuration Details

ManBot uses `config.json` for service-level settings and `.env` for secrets.

### config.json important keys:
- `ollama.baseUrl`: The URL where Ollama is running (default: `http://127.0.0.1:11434`).
- `telegram.allowedUserIds`: Comma-separated list of Telegram IDs allowed to use the bot.
- `modelRouter`: Maps complexity (`small`, `medium`, `large`) to specific Ollama model names.
- `rag.embedModel`: The model used for generating embeddings (default: `nomic-embed-text`).

### .env file:
Create a `.env` file in the root to store sensitive information:
```env
TELEGRAM_BOT_TOKEN=8330977847:AAFaq... # Your BotFather token
ALLOWED_USERS=92226334                # Your Telegram User ID
```

## 🏃 Running ManBot

Start the orchestrator:
```bash
npm run start:orchestrator
```

The orchestrator will spin up the necessary sub-processes (Planner, Executor, Tool Host). You can then interact with the bot via the telegram adapter or the command line interface depending on your configuration.

## 🔧 Environment Variables
In addition to `config.json`, ManBot can be configured via environment variables. Create a `.env` file in the root directory for secrets and machine-specific overrides:
```env
TELEGRAM_BOT_TOKEN=your_token_here
ALLOWED_USERS=your_user_id
OLLAMA_BASE_URL=http://localhost:11434
```