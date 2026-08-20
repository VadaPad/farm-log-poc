# Farm Log AI — POC

Farm Log AI is a proof-of-concept web application for simple agricultural operations accounting through natural-language input.

Instead of manually navigating multiple forms and spreadsheets, a farm owner can write:

> Today we purchased 15 tons of urea at 38,500 UAH/t, applied 6 tons to Field 7, refueled John Deere 6155 with 220 liters of diesel, and replaced a belt on the Claas for 12,500 UAH plus 3,000 UAH labor.

The system:

1. Sends the message to OpenAI.
2. Extracts structured farm events.
3. Normalizes quantities, units and entity references.
4. Shows a preview.
5. Requires user confirmation.
6. Saves confirmed events.
7. Updates inventory, fields, equipment and expenses.

## POC Goal

Validate one hypothesis:

Can natural-language input make operational farm accounting significantly easier than manually filling multiple forms or spreadsheets?

## Tech Stack

- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- Prisma
- SQLite
- Zod
- OpenAI Responses API
- GPT-5.6 Luna

## Important Principle

AI never directly modifies accounting data.

Flow:

User text → AI extraction → validation → user confirmation → deterministic backend logic → database.

See `/docs` for detailed POC requirements.
