# Analytics Dashboard + Chat with Data (Monorepo)

This repository contains a production-grade full-stack application with:

- `apps/web`: Next.js (App Router) frontend using TailwindCSS and shadcn-style components.
- `apps/api`: Express.js (TypeScript) backend with Prisma ORM and PostgreSQL.
- `services/vanna`: FastAPI Python service that uses Groq LLM to generate SQL over the same PostgreSQL database.
- `data/Analytics_Test_Data.json`: Source dataset to ingest (place the provided JSON here).

## Stack

- Monorepo: npm workspaces
- Frontend: Next.js, TailwindCSS, Chart.js
- Backend: Express.js (TS), Prisma, PostgreSQL
- AI: FastAPI (Python), Groq LLM for SQL generation

## Environment Variables

Create `.env` files per app. Minimum variables:

Frontend (`apps/web/.env.local`):

```
NEXT_PUBLIC_API_BASE=http://localhost:3001
NEXT_PUBLIC_APP_URL=https://yourapp.vercel.app
```

Backend (`apps/api/.env`):

```
DATABASE_URL=postgresql://user:pass@host:5432/dbname
VANNA_API_BASE_URL=https://your-vanna-host
VANNA_API_KEY=
PORT=3001
```

Vanna (`services/vanna/.env`):

```
DATABASE_URL=postgresql+psycopg://user:pass@host:5432/dbname
GROQ_API_KEY=...
PORT=8000
ALLOWED_ORIGINS=https://yourapp.vercel.app,http://localhost:3000
```

## Development

1. Install dependencies at the root:

```
npm install
```

2. Place `Analytics_Test_Data.json` into `data/`.

3. Set up database and Prisma:

```
cd apps/api
npx prisma generate
npx prisma migrate dev --name init
npm run db:seed
```

4. Run backend and frontend concurrently from the root:

```
npm run dev
```

Frontend at `http://localhost:3000` and backend at `http://localhost:3001`.

5. Run Vanna service:

```
cd services/vanna
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

## API Overview (apps/api)

- `GET /stats` – Totals for overview cards
- `GET /invoice-trends` – Monthly invoice count and spend
- `GET /vendors/top10` – Top 10 vendors by spend
- `GET /category-spend` – Spend grouped by category
- `GET /cash-outflow` – Expected cash outflow by date range
- `GET /invoices` – List of invoices with filters/search
- `POST /chat-with-data` – Forwards NL queries to Vanna AI and returns `{ sql, columns, rows }`

## Chat Flow

Frontend → Backend `/chat-with-data` → Vanna `/chat` → Groq generates SQL → Execute on PostgreSQL → Return structured JSON (SQL + results) → Frontend displays SQL + results table and optional chart.

## Deployment

- Frontend (Vercel): `apps/web`
- Backend (Vercel with monorepo or separate service): `apps/api`
- Vanna AI (Render/Railway/Fly.io/DigitalOcean): `services/vanna`

Ensure CORS is enabled for your Vercel domain in both backend and Vanna.

## Schema Overview

Tables (normalized): `Vendor`, `Customer`, `Category`, `Invoice`, `LineItem`, `Payment`, `Document`.

Refer to `apps/api/prisma/schema.prisma` for exact schema and relations.

## Notes

- This repo scaffolds a working baseline that you can refine to match pixel-perfect Figma.
- The ingestion script expects the provided JSON. Adjust mappers if the source structure differs.