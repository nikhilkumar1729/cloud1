CloudNative AI YouTube Pipeline
End-to-end, cloud-native pipeline that ingests high-frequency YouTube channels in real time, persists normalized metadata to Postgres, exposes a FastAPI query surface, and powers an agentic AI chatbot (Streamlit + Google ADK/Gemini).

Architecture Overview
Webhook ingestion (FastAPI on Cloud Run) – Implements the WebSub callback required by YouTube. Validates verification challenges, enriches push notifications with YouTube Data API statistics, and upserts rows into Neon Postgres.
Historical backfill scripts – Use the same YouTube Data API client to ingest the 5,000 most recent videos for each monitored channel so the database is primed before going live.
Query API – /videos/recent and /videos/count endpoints surface the latest data for verification/testing, secured via an optional static API key header.
Agentic AI Chatbot (Streamlit) – A Streamlit app deployable on Cloud Run. It uses google-adk (Gemini) to plan tool usage and calls SQL-powered analytics helpers to answer natural-language prompts about the ingested data.
Postgres (Neon) – Serverless, auto-pausing Postgres cluster that stores the normalized videos table. A unique constraint on video_id keeps the pipeline idempotent.
Repository Layout
app/                # FastAPI application code (routers, models, services)
scripts/            # CLI utilities (YouTube backfill, WebSub subscribe helper)
streamlit_app/      # Agentic chatbot UI and tool layer
data/channels.json  # Canonical list of high-frequency channels to monitor
infra/              # Dockerfiles, sample env file, deployment notes
tests/              # (placeholder for future automated tests)
requirements.txt
README.md
Prerequisites
GCP project youtube-realtime-ai with billing enabled.
Neon Postgres database and connection string, e.g.
postgresql://USER:PASSWORD@HOST/neondb?sslmode=require
YouTube Data API v3 key stored as secret YOUTUBE_API_KEY.
Webhook verification token of your choosing stored as YOUTUBE_VERIFY_TOKEN.
Gemini / google-adk key (GEMINI_API_KEY) for the Streamlit agent.
(Optional) Static API key for securing REST endpoints: PIPELINE_API_KEY.
Use infra/sample.env as a reference for environment variables.

Local Development
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export DATABASE_URL=...
export YOUTUBE_API_KEY=...
export YOUTUBE_VERIFY_TOKEN=...
uvicorn app.main:app --reload
Test endpoints locally:

curl -H "x-api-key: $PIPELINE_API_KEY" http://localhost:8000/videos/recent
Streamlit Agent
streamlit run streamlit_app/app.py
Ensure DATABASE_URL and GEMINI_API_KEY are set in the environment before launching.

Historical Backfill
Fetch the latest 5,000 videos per channel (defined in data/channels.json):

python scripts/backfill.py --limit 5000
The script reuses the SQLAlchemy layer, ensuring writes remain idempotent.

WebSub Subscription Helper
After deploying the FastAPI service, subscribe each channel topic to your Cloud Run webhook:

python scripts/subscribe_websub.py \
  --callback https://youtube-api-abc123.run.app/youtube/webhook \
  --channel-ids UCIALMKvObZNtJ6AmdCLP7Lg UCZFMm1mMw0F81Z35M0aX2QQ UCDANGgqLMuoRfpX75LP7bUQ \
  --verify-token my-youtube-verify-123
YouTube will immediately issue a verification GET request to /youtube/webhook before push notifications begin.

Cloud Run Deployment
Build and deploy the FastAPI service:

gcloud run deploy youtube-webhook-api \
  --source . \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars DATABASE_URL=... \
  --set-secrets YOUTUBE_API_KEY=YOUTUBE_API_KEY:latest,YOUTUBE_VERIFY_TOKEN=YOUTUBE_VERIFY_TOKEN:latest,PIPELINE_API_KEY=PIPELINE_API_KEY:latest
Deploy the Streamlit agent (from repo root):

gcloud run deploy youtube-agentic-chat \
  --source streamlit_app \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars DATABASE_URL=...,GEMINI_API_KEY=...
Alternatively, build container images explicitly using the Dockerfiles in infra/.

API Contracts
GET /healthz – readiness probe.
GET /videos/recent?limit=50 – returns {"count": int, "items": [...]}; requires header x-api-key when configured.
GET /videos/count?channel=markets&keyword=usa&hours=24 – returns aggregate counts for analytics and agent tooling.
GET /youtube/webhook?hub.challenge=... – handles WebSub verification.
POST /youtube/webhook – ingests push notifications from YouTube.
Security
Static API key header (x-api-key) enforced when PIPELINE_API_KEY is set.
Secrets (API keys, DB credentials) are injected via Cloud Run secrets + environment variables.
Neon Postgres enforces TLS (sslmode=require).
Deliverables Checklist
✅ FastAPI webhook + query API (Cloud Run deploy ready)
✅ Historical ingestion script for 5k videos/channel
✅ Streamlit agentic chatbot leveraging google-adk/Gemini
✅ WebSub subscription helper script
✅ Requirements + README documentation
✅ Private GitHub repo ready to be shared with indiancapital
Next Steps
Populate .env (or Cloud Run secrets) with the real credentials.
Run the backfill script to pre-load data.
Deploy FastAPI + Streamlit services to Cloud Run via the provided Dockerfiles/commands.
Execute the WebSub subscription helper so YouTube starts pushing real-time notifications.
Record the required demo video showcasing a new video flowing through the system# cloud1
