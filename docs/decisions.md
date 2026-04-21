# Architecture Decisions

## Decision 1: Use SSE for streaming

### Why

- The assistant output is one-way streaming text.
- SSE is simpler than WebSocket for this use case.
- It maps well to incremental token delivery.

### Tradeoff

- SSE is not ideal for full duplex communication.
- If later we need richer real-time interactions, WebSocket may be better.

### Interview note

- I chose the simplest transport that fits the problem instead of over-engineering.

---

## Decision 2: Use mock provider by default

### Why

- Stable and deterministic demo behavior.
- Easier to test streaming, abort, and error handling.
- Avoids dependency on external API availability during interviews.

### Tradeoff

- Less realistic than a real model endpoint.
- Real provider support is kept as an optional implementation.

### Interview note

- I optimized for reliability and explainability, not just realism.

---

## Decision 3: Keep provider logic behind an interface

### Why

- Backend can switch between mock and real providers without changing the frontend.
- Keeps request handling separate from model-specific logic.
- Makes the system easier to extend.

### Tradeoff

- Slightly more code upfront.
- Worth it because the abstraction matches real-world backend design.

### Interview note

- This shows separation of concerns and system boundaries.

---

## Decision 4: No database in MVP

### Why

- The goal is to focus on streaming, state management, and backend boundaries.
- Database work would add scope without helping the immediate interview goal.

### Tradeoff

- Conversations do not persist after refresh.
- Persistence can be added later as a follow-up iteration.

### Interview note

- I intentionally cut scope to ship a strong core quickly.
