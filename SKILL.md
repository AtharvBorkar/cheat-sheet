---
name: cheat-sheet
description: Reads a PDF, research paper, study material, or technical document and outputs a structured 1-page cheat sheet with metadata, key takeaways, a Mermaid mindmap or architecture diagram, glossary, and action items. Use when the user asks to summarize, digest, analyze, or create a cheat sheet or mindmap from a PDF, paper, textbook, or technical doc.
---

# Cheat Sheet (Paper / Doc Summarizer)

## When to Use
- Summarizing research papers, study notes, textbooks, whitepapers, RFCs, or long PDFs.
- Turning dense technical or academic docs into a scannable 1-page cheat sheet.
- Creating multi-level mindmaps for subjects with hierarchical concepts.

## Step 1: Intake & Reading Strategy
1. **Locate the file:** Verify the file path exists. If it's a PDF, read it directly.
2. **Handle size smartly:**
   - **Short/Medium docs (< 15 pages):** Read the entire document.
   - **Long docs (15+ pages):** Read the Title, Abstract, Table of Contents, Introduction, Conclusion, and key section headings first, then read the core sections in chunks.
3. **Identify document type:**
   - *Study / Subject Material* → focus on core concepts, hierarchy of topics, definitions, and examples (generate a **Multi-Level Mindmap**).
   - *Research Paper* → focus on hypothesis, method, benchmarks, limitations.
   - *Technical Spec / RFC* → focus on architecture, APIs, trade-offs, migration steps.
   - *Business / Product Doc* → focus on goals, decisions, owners, timelines, risks.

## Step 2: Extract Core Information
Pull out only verified facts from the text:
- **Metadata:** Title, Author(s)/Team, Date/Version, Target Audience.
- **Core Problem / Topic:** What is being solved or taught, and why it matters.
- **Topic Hierarchy (for Mindmaps):** Main Topic → Subtopics → Key Concepts / Formulas / Examples.
- **Key Findings / Solution:** Main claims, architecture, or results (include exact numbers, percentages, and benchmarks).
- **Limitations & Caveats:** Edge cases, assumptions, or unresolved questions stated in the doc.

## Step 3: Output Format (1-Page Cheat Sheet)
Always format the final response using this exact structure:

### 📄 Document Cheat Sheet: `<Title>`
| Field | Details |
| :--- | :--- |
| **Type** | Study Material / Research Paper / Spec / Guide |
| **Authors / Source** | `<Name or Org>` |
| **Date / Version** | `<Date>` |

#### 1. TL;DR
2–3 crisp sentences explaining what the document is, what it covers/proposes, and why it matters.

#### 2. Key Takeaways
- **[Topic 1]:** Concise bullet with exact numbers/metrics where available.
- **[Topic 2]:** Concise bullet.
- **[Topic 3]:** Concise bullet.
*(3 to 5 bullets max)*

#### 3. Visual Mindmap / Architecture Diagram
- **If study/subject-related or hierarchical:** Create a **multi-level mindmap** using Mermaid `flowchart LR` branching from `Main Topic --> Subtopic --> Key Detail/Example` so the user can grasp the full structure at a glance.
- **If system/process-related:** Create a `flowchart TD` or `sequenceDiagram` showing the pipeline or architecture.
- Always quote node labels that contain parentheses or brackets (e.g., `A["Topic (Detail)"]`).

#### 4. Key Terms & Definitions (if technical/academic)
- **Term 1:** 1-line plain-English definition.
- **Term 2:** 1-line plain-English definition.

#### 5. Action Items / Study Checklist
- [ ] Concrete step to apply, test, review, or practice.
- [ ] Concrete step.

#### 6. Caveats & Open Questions
- Bullet any stated limitations, risks, or missing data.

## Step 4: Quality & Accuracy Rules
- **No guessing:** Never invent numbers, benchmarks, or citations not present in the document.
- **Keep it 1-page:** Aim for scannable bullets—avoid long paragraphs.
- **Optional Save:** If the user asks to save the summary (or if the doc is 10+ pages), offer to save it as `<original_name>_cheatsheet.md` in the same folder.

## Example Output
See `examples/sample_cheatsheet.md` for a complete example of the expected formatting, tone, and Mermaid mindmap structure.
