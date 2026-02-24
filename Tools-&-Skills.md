ManBot's "intelligence" is extended by its ability to interact with external systems through a dynamic skills system.

## 🌐 Browser Skill (Playwright)
Powerful web interaction handling both static and dynamic (SPA) sites.
- **Stealth Mode**: Uses `playwright-extra` to bypass common bot detection.
- **Persistent Context**: Cookies and session data can be stored in `data/browser` to maintain logins across tasks.
- **Conversion**: Automatically converts HTML to clean Markdown for LLM consumption.
- **Screenshots**: Can capture PNGs for visual verification.

## 🐚 Shell Skill
Safe execution of terminal commands within a configurable sandbox.
- **Sandbox**: Restricted to `toolHost.sandboxDir` (defined in `config.json`).
- **Commands**: Support for standard Unix tools (`grep`, `sed`, `awk`, `cat`, `ls`).
- **Timeout**: Each command has a hard execution timeout to prevent hanging processes.

## 🧠 RAG (Retrieval-Augmented Generation)
Session-scoped semantic memory.
- **Embeddings**: Uses `nomic-embed-text` by default.
- **Storage**: SQLite with the `sqlite-vss` extension for native vector search performance on macOS/Linux.
- **Scoping**: By default, search is limited to the current conversation ID to prevent data leakage between users/sessions.

## 🔍 Search Skill
Wraps web search engines to provide the agent with real-time information from the internet.
