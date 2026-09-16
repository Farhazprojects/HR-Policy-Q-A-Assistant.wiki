# Testing

## Automated tests

The project has **72 automated tests** in six groups. They run on every push to GitHub, and a green tick on the repository means they all passed.

| Group | Checks |
|---|---|
| Authentication | Sign-in, sessions and wrong passwords |
| Access control | Each role can only reach its own screens and data |
| Document processing | Reading PDFs, splitting passages and indexing |
| RAG pipeline | Grounded answers, sources, refusals and confidence |
| Answering modes | Mode selection and automatic backup |
| Features | Policy search, leave, acknowledgements and dashboards |

Run them locally with `npm test`.

## Internal prototype testing checklist

For team members testing the live app. Record the result and any issue for each check.

| # | Sign in as | Check | Expected result |
|---|---|---|---|
| 1 | Each role | Sign in and look at the menu | Only that role's screens appear |
| 2 | Employee | Ask *"How many days of annual leave are employees entitled to?"* | Grounded answer citing the Employee Leave Policy |
| 3 | Employee | Open a source under **Show explainability** | The supporting policy text appears |
| 4 | Employee | Ask *"What is the company's policy on purchasing private aircraft?"* | The app refuses and suggests contacting HR |
| 5 | Employee | Ask *"How many days of sick leave do I get?"* in Gemini and in Local | Gemini answers from personal leave; Local may refuse |
| 6 | Employee | Search for *annual leave* | The Employee Leave Policy appears first |
| 7 | Employee | Submit a leave request | It appears in your request list |
| 8 | Employee | Acknowledge a policy | It moves to completed |
| 9 | HR Officer | Upload a text-based policy PDF, then ask about it | It is indexed and can be answered |
| 10 | HR Officer | Open the HR Dashboard | The charts show current figures |
| 11 | Employee | Visit an HR page directly | Access is denied |
| 12 | Admin | Open AI Governance | The recent questions and audit events appear |

More detail: [test strategy](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/testing/test-strategy.md) and [traceability matrix](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/testing/traceability-matrix.md).
