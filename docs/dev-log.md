# Development Log

## 2026-04-21

### What I did

- Defined the project as a learning-focused, interview-friendly streaming chat app.
- Chose a mock-first provider strategy with optional real provider support.
- Planned a monorepo structure with frontend, backend, shared, and docs.

### What I learned

- A small but well-structured project is more useful for interviews than a feature-heavy demo.
- SSE is a good fit for one-way streaming output.
- Keeping the provider behind an interface makes the system easier to explain and extend.

### Problems encountered

- Need a design that is stable enough for live demoing.
- Need to avoid over-scoping into auth, database, and multiple providers too early.

### How I solved them

- Reduced scope to the smallest useful production-like version.
- Separated mock provider from real provider.
- Added docs as first-class project artifacts.

### Interview angle

- I can explain why I chose SSE over WebSocket.
- I can explain how I separated transport, provider logic, and UI state.
- I can explain why mock-first improves demo reliability.

### Next action

- Define the backend contract and stream event format.
