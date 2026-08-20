# AGENTS.md

## Project

Farm Log AI POC.

Read all files in `/docs` before making architectural decisions.

## Primary Goal

Build a polished local proof-of-concept demonstrating:

natural language → structured agricultural events → confirmation → database updates.

## Engineering Priorities

1. Correctness
2. Simplicity
3. Clear domain model
4. Good UX
5. Type safety
6. Testability

Do not overengineer.

## Required Stack

- Next.js
- TypeScript
- Tailwind
- shadcn/ui
- Prisma
- SQLite
- Zod
- official OpenAI JavaScript SDK
- Responses API
- gpt-5.6-luna

Do not substitute another AI model.

## AI Rule

LLM output is untrusted input.

Every AI response must pass validation before reaching business logic.

AI must never write directly to Prisma.

## UX

The interface should feel like a serious modern B2B SaaS product.

Avoid:

- agricultural clip-art
- excessive green colors
- giant gradients
- gimmicky AI visuals
- excessive cards
- dashboard clutter

Prefer:

- restrained neutral palette
- excellent typography
- whitespace
- clear data hierarchy
- subtle borders
- desktop-first responsive layout
- high information density without feeling crowded

## POC

Do not add features outside `docs/POC_SCOPE.md` unless they are technically necessary.

## Code

Keep modules small and explicit.

Business logic should not live inside React components.

Add tests for:

- AI output schema
- unit normalization
- event application
- inventory calculations
- ambiguous entity matching
