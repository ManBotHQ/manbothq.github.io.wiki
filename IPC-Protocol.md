ManBot uses a highly structured, line-delimited JSON (JSONL) protocol for all internal communication. This ensures process isolation and language agnosticism.

## Transport layer
- **Method**: `stdin` / `stdout`
- **Format**: JSONL (one JSON object per line)
- **Encoding**: UTF-8
- **Atomicity**: Each message is a self-contained, valid JSON object.

## Envelope Specification

All messages are wrapped in a standard Envelope, validated via Zod:

```typescript
interface Envelope<T = any> {
  id: string;              // Unique message ID (UUID v4)
  correlationId?: string;  // ID of the request this message responds to
  timestamp: number;       // Unix timestamp in ms
  from: string;            // Name of the sender process
  to: string;              // Name of the target process
  type: string;            // Message type (e.g., 'task.create')
  version: "1.0";
  payload: T;              // Type-specific data
}
```

## Message Types

### 1. Request/Response
Requests have a unique `id`. Responses and Errors must include the `correlationId` matching the request `id`.

### 2. Events (Fire-and-forget)
Events are used for non-blocking notifications, primarily sent to the Logger Service (e.g., `event.task.node.completed`).

## Core Message Catalog

| Operation | Type | Source → Target |
|---|---|---|
| **Planning** | `plan.create` | Core → Planner |
| **Execution** | `plan.execute` | Core → Executor |
| **Tool Use** | `tool.execute` | Executor → Tool Host |
| **Memory** | `memory.semantic.search` | Executor → RAG Service |
| **Reflection** | `reflection.evaluate` | Executor → Critic Agent |

## Reliability Rules
- Every **Request** must receive a **Response** or an **Error**.
- The **Core Orchestrator** is responsible for routing, timeouts, and retries.
- All services are encouraged to be stateless (except dedicated memory services).