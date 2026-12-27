---
name: doc-summarizer
description: Reads a PDF or technical document and outputs a 1-page cheat sheet with key takeaways, a visual diagram, and action items. Use when the user asks to summarize, digest, or create a cheat sheet from a PDF, paper, or technical doc.
---

# Paper / Doc Summarizer

When the user provides a PDF, markdown, or technical document to summarize:

## 1. Read & Extract
- Read the full document (or key sections if very large: abstract, headings, conclusion, tables).
- Identify the core problem, proposed solution/findings, and any metrics or caveats.

## 2. Output Format (1-Page Cheat Sheet)
Present a concise, scannable summary with these exact sections:

1. **TL;DR (2–3 sentences):** What this document is about and why it matters.
2. **Key Takeaways (3–5 bullets):** The most important facts, findings, or decisions.
3. **Architecture / Flow Diagram:** A simple `mermaid` flowchart or sequence diagram illustrating the main concept or process.
4. **Action Items / Next Steps:** Concrete things the user should do, test, or remember based on the doc.
5. **Open Questions / Caveats:** Any limitations, assumptions, or missing details.

## 3. Rules
- Keep it under 1 page (concise bullets, no fluff).
- Quote exact numbers, dates, or limits from the document—never guess.
- If the user asks to save it, write it as a markdown file next to the original document (e.g., `<filename>_cheatsheet.md`).