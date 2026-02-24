ManBot uses **Vitest** for its testing suite, covering unit tests for core utilities and services, as well as integration tests for the task pipeline.

## Running Tests

To run the full test suite:
```bash
npm test
```

## Test Structure

Tests are located in `src/**/__tests__/`.

### Unit Tests
- **Graph Utils**: Validates DAG logic (`src/shared/__tests__/graph-utils.test.ts`).
- **Task Memory**: SQLite CRUD verification (`src/services/__tests__/task-memory.test.ts`).
- **RAG Service**: Verifies embedding and search functionality (`src/services/__tests__/rag-service.test.ts`).

### Integration Tests
- **Archiving Flow**: Tests the `/new` command, which handles conversation history summarization and RAG indexing (`src/__tests__/archiving.test.ts`).

## Guidelines for Contributors
- Always add unit tests for new services or shared utilities.
- Integration tests should be used for cross-process communication logic.
- Ensure all tests pass before submitting a Pull Request.