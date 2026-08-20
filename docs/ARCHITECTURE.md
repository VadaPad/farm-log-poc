# Architecture

## High-Level Flow

User
↓
Chat UI
↓
POST /api/parse
↓
OpenAI GPT-5.6 Luna
↓
Structured JSON
↓
Zod Validation
↓
Entity Resolution
↓
Draft Events
↓
Preview UI
↓
User Confirmation
↓
Deterministic Event Processor
↓
SQLite / Prisma
↓
Dashboard Updates

## Important Separation

OpenAI is responsible only for:

- understanding natural language
- identifying event types
- extracting values
- normalizing user wording
- detecting ambiguity

OpenAI must NOT:

- directly modify database records
- calculate inventory state
- silently fix inconsistent data
- invent missing entities
- make accounting decisions

Backend code is responsible for:

- validation
- database writes
- inventory calculations
- totals
- event persistence
- corrections

## Technology

Frontend + Backend:
Next.js App Router

Language:
TypeScript

UI:
Tailwind CSS + shadcn/ui

Database:
SQLite

ORM:
Prisma

Validation:
Zod

AI:
OpenAI Responses API

Model:
gpt-5.6-luna

## Environment Variables

OPENAI_API_KEY
OPENAI_MODEL=gpt-5.6-luna
DATABASE_URL=file:./dev.db
