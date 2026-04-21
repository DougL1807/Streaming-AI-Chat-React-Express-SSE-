# Interview Notes

## Project elevator pitch

I built a minimal production-like streaming AI chat app with React, Express, and SSE. The goal was to practice real-time UI state, backend streaming, provider abstraction, and debugging patterns in a way that is easy to explain in interviews.

## What this project demonstrates

- React state design
- Incremental UI updates during streaming
- Express request handling
- SSE stream formatting
- Provider abstraction
- Abort and error handling
- Basic production thinking

## Core talking points

- Why SSE was chosen for one-way token streaming
- How the frontend updates the last assistant message incrementally
- How the backend separates request handling from provider logic
- Why mock provider is the default
- How abort is handled when the user stops generation
- What would need to change to support persistence later

## Questions I should be ready for

- Why not WebSocket?
- Why use a mock provider first?
- How do you parse SSE on the client?
- What happens if the client disconnects?
- How do you model streaming state in React?
- How would you add persistence?
- How would you productionize this?

## Short answers

- SSE was the simplest fit for one-way streaming text.
- Mock provider makes the demo stable and easy to debug.
- Provider abstraction keeps the backend extensible.
- Streaming UI needs separate states for loading, streaming, done, and error.
- Persistence is intentionally out of scope for the MVP.
