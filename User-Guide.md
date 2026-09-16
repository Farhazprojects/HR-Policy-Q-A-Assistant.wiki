# User Guide

What each screen does. Everyone signs in on the same page, and the menu only shows the screens your role can use.

## Employee

| Screen | What you can do |
|---|---|
| **Dashboard** | See your recent activity and pending acknowledgements, and jump to the main tools |
| **Ask AI** | Ask an HR question and get an answer with its sources |
| **Policy Search** | Search the policies by keyword or topic and open any document |
| **Leave Request** | Submit a leave request and see your past requests |
| **Acknowledgements** | Confirm you have read policies assigned to you |

### Using Ask AI

1. Type your question, or click one of the suggested questions.
2. Choose a mode beside **Send**: **Gemini**, **Ollama** or **Local**. A mode that is not available is greyed out, and hovering over it explains why.
3. Read the answer. A green **Grounded** label means it came from the policies. An amber **Fallback** label means the policies did not cover the question.
4. Click **Show explainability** to see the sources, their scores, the confidence score and which AI model answered.

**Note:** leave requests are saved but not sent for approval. Approval workflows are outside the scope of this prototype.

## HR Officer

HR Officers can use everything employees can, plus:

| Screen | What you can do |
|---|---|
| **HR Dashboard** | See the number of policies, questions and acknowledgements, with charts of answer outcomes, confidence levels and the most-used policies |
| **Upload Policy** | Upload a policy PDF and watch it being processed and indexed |
| **Policy Library** | View every policy, its version and processing status |

Uploaded PDFs must contain selectable text. Scanned image-only documents are not supported.

## Administrator

Administrators can use everything above, plus:

| Screen | What you can do |
|---|---|
| **AI Governance** | Monitor grounded and refused answers, retrieval quality, access control and the audit log |
| **System Overview** | See how the system is built and the status of each service |
