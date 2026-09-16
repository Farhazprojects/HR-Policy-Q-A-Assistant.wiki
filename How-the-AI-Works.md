# How the AI Works

The assistant uses **Retrieval-Augmented Generation (RAG)**. Instead of letting an AI model answer from its general knowledge, the app first **retrieves** the relevant passages from the approved policies, and the model may only use those passages.

## 1. Finding the right policy passages

Each question is compared with every stored policy passage, and each passage gets a similarity score. The best four are kept.

With Gemini, the comparison is based on **meaning**, so *"vacation days"* finds the *Annual Leave* section even though the words differ. In Local mode, the comparison is based on **matching words**, which works offline but misses different wording.

## 2. Checking the passages are good enough

A passage is only used if its score reaches a minimum **relevance threshold**:

| Mode | Threshold |
|---|---|
| Local | 0.72 |
| Gemini (and Ollama, which uses the same search) | 0.61 |

The two numbers differ because each method scores on its own scale. Both were chosen by comparing the scores of questions the policies cover with questions they do not.

## 3. Refusing instead of guessing

If **no passage** reaches the threshold, the app replies:

> *"I could not find sufficient information in the approved HR policy documents to answer this question. Please contact HR for clarification."*

**No AI model is called** in this case, so an unrelated question (for example about buying private aircraft) can never produce an invented policy.

## 4. Writing the answer

The chosen AI model receives the question and the matching passages, with strict instructions:

- use only the supplied policy text
- never invent policy or rely on general knowledge
- say plainly when the passages do not answer the question
- recognise everyday words the policy words differently (for example, *sick leave* is covered by *personal leave*)
- recommend contacting HR where judgement is needed

## 5. Showing sources and confidence

Every answer lists its sources (document, page, section), and each can be expanded to show the exact policy text.

The **confidence score** is calculated by the app from how strongly the passages matched. The AI model is never asked how confident it is. The score shows the strength of the evidence, not a guarantee that the answer is correct.

## 6. Three modes and automatic backup

| Mode | Finds passages with | Writes the answer with |
|---|---|---|
| **Gemini** | Gemini embeddings | Gemini |
| **Ollama** | The same Gemini search | Ollama Cloud (`gpt-oss:20b`) |
| **Local** | Word matching | Quotes the policy directly, no AI model |

If the chosen model is busy or out of free quota, the same passages are passed to the next one (**Gemini → Ollama → Local**) and the answer says which model wrote it. Gemini is given 15 seconds per attempt.

More detail: [RAG pipeline documentation](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/architecture/rag-pipeline.md) and [AI governance](https://github.com/Farhazprojects/HR-Policy-Q-A-Assistant/blob/main/docs/ai-governance.md).
