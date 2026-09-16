# System Architecture

![How the HR Policy Q&A Assistant works](images/architecture.png)

## The main parts

| Part | What it does | Built with |
|---|---|---|
| **Website** | The pages people use: Ask AI, Policy Search, dashboards | Next.js, React, TypeScript, Tailwind CSS |
| **API** | Checks who is signed in and what they may see, and serves the data | Node.js, Express, TypeScript |
| **AI engine (RAG)** | Finds matching policy passages, checks they are relevant and builds the answer | TypeScript, pdfjs-dist |
| **Database** | Stores users, policies, searchable passages, questions, sources and the audit log | PostgreSQL, Prisma |
| **AI models** | Write the answers | Gemini, Ollama Cloud, or a local offline mode |

In the live version, the website and API run together as one service on Render, with the database on Neon.

## What happens when someone asks a question

1. **Ask:** the employee types a question on the website.
2. **Check login:** the API confirms who they are and their role.
3. **Search:** the AI engine finds the policy passages that best match the question.
4. **Write:** if a passage is relevant enough, an AI model writes the answer using only those passages. If none is, the app says it cannot answer and suggests contacting HR.
5. **Show:** the answer appears with its source document, page, section and confidence score.

## What happens when HR adds a policy

1. An HR Officer uploads a policy PDF.
2. The text is read page by page and split into short passages, keeping their section headings.
3. Each passage is turned into a searchable "embedding" and saved in the database.
4. The new policy can be searched and asked about straight away.

## Database tables

| Table | Holds |
|---|---|
| User | Accounts and roles (Employee, HR Officer, Admin) |
| PolicyDocument | Uploaded policies, versions and processing status |
| PolicyChunk | Searchable policy passages and their embeddings |
| Question | Every question asked and how it was answered |
| Citation | The sources behind each answer |
| LeaveRequest | Submitted leave requests |
| PolicyAcknowledgement | Which employees have acknowledged which policies |
| AuditLog | A record of logins, uploads, questions and denied access |

## Where the code lives

```
src/
├── ai/          AI engine: reading PDFs, search, AI models, confidence
├── backend/     API: routes, login and roles, business logic
├── database/    Database schema and demo data
└── frontend/    Website pages and components
tests/           Automated tests
docs/            Detailed technical documentation
```

More detail: [architecture](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/architecture/implementation-architecture.md), [database design](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/architecture/database-design.md), [API reference](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/architecture/api-reference.md).
