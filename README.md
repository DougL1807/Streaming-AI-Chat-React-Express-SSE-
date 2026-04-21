# Streaming AI Chat

A minimal production-like AI chat app built with React, Express, and SSE.

## Why this project exists

This project is designed as a learning-focused showcase for:

- real-time streaming
- frontend state management
- backend request handling
- provider abstraction
- error handling and debugging
- interview preparation

## Features

- Streaming assistant responses via SSE
- Incremental UI updates
- Stop / abort generation
- Mock provider by default
- Optional real provider mode
- Basic validation and error handling

## Architecture

- Frontend: React
- Backend: Express
- Streaming: SSE
- Provider layer: mock / real
- Shared contract: frontend and backend types

## Repo structure

- `frontend/`: React UI
- `backend/`: Express API and SSE streaming
- `shared/`: shared types and contracts
- `docs/`: project state, dev log, architecture decisions, interview notes

## Documentation

- [Project State](docs/project-state.md)
- [Development Log](docs/dev-log.md)
- [Architecture Decisions](docs/decisions.md)
- [Interview Notes](docs/interview-notes.md)

## Getting started

1. Install dependencies
2. Set up environment variables
3. Run backend
4. Run frontend

## Design decisions

- Why SSE instead of WebSocket
- Why mock provider first
- Why provider abstraction matters
- Why persistence is not in the MVP

## Next improvements

- Conversation persistence
- Request tracing
- Basic metrics
- Tests
- Deployment setup

## Interview summary

This project is meant to show how I think about:

- system boundaries
- streaming UX
- maintainable backend design
- tradeoffs
- practical debugging

## License

MIT
