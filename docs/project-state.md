# Project State

## Goal

Build a minimal production-like streaming AI chat app for learning, GitHub showcase, and interview preparation.

## Current status

- Frontend: not started
- Backend: not started
- Streaming: not started
- Provider: mock-first design planned
- Docs: initialized

## Current architecture

- Frontend: React
- Backend: Express
- Streaming: SSE
- Provider mode: mock by default, real optional
- Shared contract: yes

## Fixed decisions

- Use SSE for one-way token streaming
- Default to mock provider for stable demos
- Keep provider logic behind an interface
- No auth in MVP
- No database in MVP
- UI must support streaming, done, error, and abort states

## Next step

- Define the API contract and SSE event format

## Open questions

- Exact message schema for stream chunks
- Exact error format between backend and frontend
