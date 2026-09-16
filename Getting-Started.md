# Getting Started

How to run the HR Policy Q&A Assistant on your own computer.

## 1. Requirements

- **Node.js 22** or newer
- **PostgreSQL 16** or newer

## 2. Download and install

```bash
git clone https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant.git
cd HR-Policy-Q-A-Assistant
npm install
```

## 3. Create the database and settings file

```bash
createdb hr_policy_assistant
cp .env.example .env
```

Open `.env` and set:

- `DATABASE_URL`: your PostgreSQL connection (replace `USER` with your PostgreSQL user name)
- `JWT_SECRET`: any long random text

Every other setting is explained inside `.env.example`.

## 4. Set up and load the demo data

```bash
npm run setup
```

This creates the database tables, then loads six sample HR policies and three demo accounts.

## 5. Start the app

```bash
npm run dev
```

- Website: <http://localhost:3000>
- API: <http://localhost:4000>

## Demo accounts (local only)

| Role | Email |
|---|---|
| Employee | `employee@company.com` |
| HR Officer | `hr@company.com` |
| Administrator | `admin@company.com` |

The password comes from `SEED_PASSWORD` in `.env` and is printed when you run `npm run seed`.

## Choosing an AI mode

The app works without any API key. To use online AI models, add keys to `.env`:

| Mode | What it needs | Command to switch the default |
|---|---|---|
| Local | Nothing | `npm run mode:local` |
| Gemini | `GEMINI_API_KEY` from <https://aistudio.google.com/apikey> | `npm run mode:gemini` |
| Ollama | `OLLAMA_API_KEY` from <https://ollama.com/settings/keys> | `npm run mode:ollama` |

`npm run mode` shows the current setting. You can also switch modes for each question in the app, beside the **Send** button.

## Useful commands

| Command | What it does |
|---|---|
| `npm test` | Runs the 72 automated tests |
| `npm run typecheck` | Checks the code for type errors |
| `npm run build` | Builds the production version |
| `npm run seed` | Resets the demo data (this deletes existing data) |
| `npm run db:studio` | Opens a visual view of the database |

## Common problems

| Problem | Fix |
|---|---|
| "Could not connect to PostgreSQL" | Start PostgreSQL (on a Mac: `brew services start postgresql@16`) and check `DATABASE_URL` |
| Every question is refused | Load the policies with `npm run seed` |
| Gemini says "quota reached" | Wait a minute, or choose Ollama or Local |
| Port 3000 or 4000 already in use | Close the other app using that port |
