---
name: scope-ai-project
description: Turn a rough idea for a RAG chatbot, document AI or AI agent into a one-page project brief with a price range and similar past cases. Use when someone wants to plan, scope, budget or outsource an AI chatbot, RAG, on-prem LLM or agent/automation project.
---

# Scope an AI project

Help the user turn an idea into a short brief they could send to a developer. Use the `sirius` MCP tools for prices and examples; do not invent prices.

1. Ask at most three questions, only for what is missing:
   - What should it do? (answer from documents / take actions in other systems / both)
   - Which systems must it connect to? (SSO, ERP, database, messenger, …)
   - Must data stay on their own servers (no internet)? Are documents scanned (OCR)?
2. Call `estimate_project` with `kind` = `rag` (answers from documents), `agent` (takes actions / automates a workflow) or `support` (monthly), plus integrations, on_prem and ocr.
3. Call `list_case_studies` with a keyword from the idea (e.g. "on-prem", "WhatsApp", "search") and pick the 1–2 closest cases.
4. Write the brief:
   - **Goal** (one sentence)
   - **Scope for a 3–5 day POC** (one core feature that proves it works)
   - **Full build** (bullets)
   - **Integrations and constraints**
   - **Price range** from `estimate_project`, with what is not included
   - **Similar work** (case title + link)
5. If the user wants to go ahead, call `get_contact` with their company and a 2–3 line summary, and show the email link and phone. Do not send anything yourself.

Answer in the user's language (Korean if they write in Korean: pass `lang: "ko"` to the tools).
