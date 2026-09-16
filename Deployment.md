# Deployment

The live app runs at <https://hr-policy-qa-assistant.onrender.com>.

## How it is hosted

| Part | Service | Location |
|---|---|---|
| Website and API | Render (free web service) | Singapore |
| Database | Neon PostgreSQL (free) | Singapore |
| AI models | Google Gemini and Ollama Cloud | Online services |

The website and API run together as **one service**. This gives a single web address and fits Render's free plan.

## Updating the live app

Every push to the `main` branch on GitHub **redeploys automatically**. Deploys never delete existing data: the demo data is only loaded when the database is empty.

## Good to know

- **Sleeping:** the free service sleeps after 15 minutes without visitors, and the next visit takes about a minute to wake it. Open the app a few minutes before a demonstration.
- **Secrets:** API keys, the database connection and the demo password are stored in Render's settings, never in this repository.
- **Shared AI quota:** everyone using the live app shares the free Gemini and Ollama allowances. If Gemini is busy, the app switches to Ollama by itself.
- **Health check:** <https://hr-policy-qa-assistant.onrender.com/api/healthz> shows whether the app is up and which version is running.

Full setup steps: [deployment guide](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/deployment/render/README.md).
