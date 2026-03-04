# AI Kiosk RAG Backend

Manual SQL to run (run in your Postgres DB):

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding VECTOR(1536)
);
```

Run:

```bash
npm install
cp .env.example .env
# set DATABASE_URL and OPENAI_API_KEY in .env
npx ts-node src/index.ts
```
