# Skillsmith Concept

**Skillsmith** aims to turn tool documentation into clean, structured skills that AI agents can reliably use.

## High-level flow

1. Input: API docs, OpenAPI, README, or plain text description of a tool
2. Analysis: Extract actions, parameters, return types, constraints
3. Generation: Produce a FastMCP-compatible skill (server.py + README)
4. Validation: Basic schema and description checks
5. Output: Ready-to-use skill folder

## Design principles

- Prefer standard library + minimal dependencies
- Explicit over clever
- Skills must be understandable by both humans and LLMs
- Output should be production-oriented, not just demos
