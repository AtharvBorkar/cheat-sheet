---
name: doc-summarizer
description: Reads a PDF, research paper, or technical document and outputs a structured 1-page cheat sheet with metadata, key takeaways, a Mermaid diagram, glossary, and action items. Use when the user asks to summarize, digest, analyze, or create a cheat sheet from a PDF, paper, spec, or technical doc.
---

# Paper / Doc Summarizer

## When to Use
- Summarizing research papers, whitepapers, RFCs, API specs, or long PDFs.
- Turning dense technical docs into a scannable 1-page cheat sheet.
- Extracting action items, architecture flows, and key metrics from a document.

## Step 1: Intake & Reading Strategy
1. **Locate the file:** Verify the file path exists. If it's a PDF, read it directly.
2. **Handle size smartly:**
   - **Short/Medium docs (< 15 pages):** Read the entire document.
   - **Long docs (15+ pages):** Read the Title, Abstract, Table of Contents, Introduction, Conclusion, and key section headings first, then read the core methodology/results sections in chunks.
3. **Identify document type:**
   - *Research Paper* → focus on hypothesis, method, benchmarks, limitations.
   - *Technical Spec / RFC* → focus on architecture, APIs, trade-offs, migration steps.
   - *Business / Product Doc* → focus on goals, decisions, owners, timelines, risks.

## Step 2: Extract Core Information
Pull out only verified facts from the text:
- **Metadata:** Title, Author(s)/Team, Date/Version, Target Audience.
- **Core Problem:** What problem is being solved, and why existing approaches fall short.
- **Key Findings / Solution:** The main claims, architecture, or results (include exact numbers, percentages, and benchmarks).
- **Process / Architecture:** How the system, experiment, or workflow operates step by step.
- **Limitations & Caveats:** Edge cases, assumptions, or unresolved questions stated in the doc.

## Step 3: Output Format (1-Page Cheat Sheet)
Always format the final response using this exact structure:

### 📄 Document Cheat Sheet: `<Title>`
| Field | Details |
| :--- | :--- |
| **Type** | Research Paper / Spec / Guide |
| **Authors / Source** | `<Name or Org>` |
| **Date / Version** | `<Date>` |

#### 1. TL;DR
2–3 crisp sentences explaining what the document is, what it found/proposes, and why it matters.

#### 2. Key Takeaways
- **[Topic 1]:** Concise bullet with exact numbers/metrics where available.
- **[Topic 2]:** Concise bullet.
- **[Topic 3]:** Concise bullet.
*(3 to 5 bullets max)*

#### 3. Visual Flow / Architecture
Include a clean `mermaid` diagram (`flowchart TD`, `flowchart LR`, or `sequenceDiagram`) showing the main pipeline, architecture, or decision flow. Quote node labels that contain parentheses or brackets.

#### 4. Key Terms & Definitions (if technical)
- **Term 1:** 1-line plain-English definition.
- **Term 2:** 1-line plain-English definition.

#### 5. Action Items / Next Steps
- [ ] Concrete step to apply, test, or follow up on.
- [ ] Concrete step.

#### 6. Caveats & Open Questions
- Bullet any stated limitations, risks, or missing data.

## Step 4: Quality & Accuracy Rules
- **No guessing:** Never invent numbers, benchmarks, or citations not present in the document.
- **Keep it 1-page:** Aim for scannable bullets—avoid long paragraphs.
- **Optional Save:** If the user asks to save the summary (or if the doc is 10+ pages), offer to save it as `<original_name>_cheatsheet.md` in the same folder.