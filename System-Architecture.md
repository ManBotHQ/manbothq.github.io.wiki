ManBot is built on a multi-process, service-oriented architecture to ensure reliability and separation of concerns.

## Core Design Principles

### 1. Process Isolation
Every agent and service runs in its own Node.js process. This ensures that a crash in one component (e.g., a browser tool failure) does not take down the entire system.

### 2. Type-Safe IPC
Processes communicate via **JSONL (line-delimited JSON) over stdin/stdout**. All messages are wrapped in a standard "Envelope" and validated using Zod schemas. 
- **Envelopes** include `id`, `from`, `to`, `type`, `version`, and `payload`.
- **Orchestrator** acts as the central router, multiplexing stdout from child processes and forwarding envelopes based on their `to` field.

### 3. Capability Graph Execution
Tasks are not linear. The system uses Directed Acyclic Graphs (DAG) to represent complex plans, allowing for parallel execution and structured dependency management.

---

## Components

| Component | Responsibility |
|---|---|
| **Orchestrator** | Process management, message routing, session persistence, and adapter management (Telegram). |
| **Planner Agent** | Decomposes goals into DAG plans using LLMs. |
| **Executor Agent** | Traverses the DAG, dispatches nodes to specialized services, and manages the revision loop. |
| **Critic Agent** | Reflects on output (PASS/REVISE) based on the original goal. |
| **Model Router** | Maps task complexity (Small, Medium, Large) to specific local model names. |
| **RAG Service** | Handles local embeddings (Ollama) and vector search (SQLite with extension). |
| **Tool Host** | Manages sandboxed execution of shell, browser, and filesystem tools. |

---

## Data Flow

```mermaid
graph TD
    User([User]) <--> Adapter[Telegram/Web Adapter]
    Adapter <--> Orchestrator
    Orchestrator <--> Planner[Planner Agent]
    Orchestrator <--> Executor[Executor Agent]
    Executor <--> ToolHost[Tool Host]
    Executor <--> RAG[RAG Service]
    Executor <--> LLM[Ollama/External LLM]
    Executor <--> Critic[Critic Agent]
```

1. **Request**: User sends a goal via an adapter.
2. **Planning**: Orchestrator sends `plan.create` to the Planner.
3. **Execution**: Executor receives the plan and starts a node dispatch loop.
4. **Tool Use**: Nodes trigger `node.execute` requests to the Tool Host or RAG Service.
5. **Reflection**: Output is passed to the Critic; if REVISE is returned, the Executor triggers a revision.
6. **Delivery**: Final aggregated result is sent back to the User.
