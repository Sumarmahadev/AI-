## CuraLink — AI Medical Research Assistant (MERN + open-source LLM)

### What this prototype does
- **Structured input**: disease (optional), query (required), location (optional)
- **Deep retrieval** (50–200 candidates/query): PubMed + OpenAlex + ClinicalTrials.gov
- **Normalize → dedupe → rank** with:  
  \(score = relevance·0.5 + recency·0.2 + credibility·0.2 + keyword\_density·0.1\)
- **Evidence scoring (0–100)** and **conflict grouping** (positive/negative/neutral)
- **Reasoning with an open-source LLM** via **Ollama** (no OpenAI/Gemini)
- **Multi-turn context** stored in **MongoDB**; follow-ups reuse disease/location

### Project structure
```
curalink/
  backend/
    src/
      config/            # env + logger
      controllers/       # REST handlers
      db/                # Mongo connection
      models/            # Mongo conversation schema
      routes/            # /api/query, /api/follow-up
      services/
        pipeline/        # parse, expand, session, runAssistant
        retrieval/       # PubMed, OpenAlex, ClinicalTrials.gov
        ranking/         # scoring, evidence, conflict detection
        llm/             # prompt builder + Ollama client
      utils/             # fetch, text, http errors
  frontend/
    src/
      components/        # structured answer renderer
      lib/               # axios client
```

### Local setup
#### 1) Start MongoDB
Use local MongoDB or Atlas.

#### 2) Start Ollama + pull a model
Example:
```bash
ollama serve
ollama pull mistral
```

#### 3) Backend
```bash
cd backend
copy .env.example .env
npm install
npm run dev
```
Backend runs on `http://localhost:8080` and APIs are under `http://localhost:8080/api`.

#### 4) Frontend
```bash
cd ../frontend
copy .env.example .env
npm install
npm run dev
```
Frontend runs on `http://localhost:5173`.

### Deployment notes (hackathon-friendly)
- **Backend (Render/Railway)**: set env vars from `backend/.env.example`
- **Frontend (Vercel/Netlify)**: set `VITE_API_BASE_URL` to the deployed backend `/api`
- **Ollama**: for cloud deployment, run Ollama on the same host or swap `ollamaClient` to a Hugging Face Inference Endpoint you host yourself (still open-source).

