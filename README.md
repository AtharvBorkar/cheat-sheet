# cheat-sheet

A Claude AI skill that turns PDFs, research papers, study materials, and technical documents into structured 1-page cheat sheets complete with Mermaid mindmaps or architecture diagrams, glossaries, and actionable checklists.

## Features

- **Document-aware intake:** Adapts extraction focus based on document type:
  - *Study / Subject Material* — core concepts, topic hierarchy, definitions, examples, and multi-level mindmaps
  - *Research Papers* — hypothesis, method, benchmarks, and limitations
  - *Technical Specs / RFCs* — architecture, APIs, trade-offs, and migration steps
  - *Business / Product Docs* — goals, decisions, owners, timelines, and risks
- **Smart reading strategy:** Reads short/medium documents (`< 15` pages) in full; for longer documents (`15+` pages), scans the title, abstract, table of contents, introduction, conclusion, and key headings first before reading core sections in chunks.
- **Visual diagrams:** Generates Mermaid `flowchart LR` multi-level mindmaps for hierarchical/study topics, or `flowchart TD` / `sequenceDiagram` diagrams for systems and processes.
- **Strict accuracy:** Extracts only verified facts, metrics, and limitations directly from the source document—no invented numbers or citations.
- **Optional file export:** Offers to save the output as `<original_name>_cheatsheet.md` alongside the source document when requested or for documents with 10+ pages.

## Repository Structure

```text
cheat-sheet/
├── SKILL.md                        # Skill definition, workflow steps, and output rules
├── examples/
│   └── sample_cheatsheet.md        # Complete example output (OS Process Scheduling)
├── .github/
│   └── workflows/
│       └── claude.yml              # GitHub Action to trigger @claude via OpenRouter
└── README.md
```

## Cheat Sheet Output Format

Every generated cheat sheet follows a scannable 1-page layout defined in [SKILL.md](SKILL.md):

1. **Metadata table** — Document title, type, authors/source, and date/version
2. **TL;DR** — 2–3 sentence summary of what the document covers and why it matters
3. **Key Takeaways** — 3–5 concise bullets with exact numbers/metrics where available
4. **Visual Mindmap / Architecture Diagram** — Mermaid diagram summarizing hierarchy or flow
5. **Key Terms & Definitions** — Plain-English 1-line definitions (for technical/academic docs)
6. **Action Items / Study Checklist** — Concrete steps to apply, review, or practice
7. **Caveats & Open Questions** — Stated limitations, risks, or unresolved questions

## Installation

### Option 1: Claude Code (Global — all projects)

**macOS / Linux:**

```bash
git clone https://github.com/AtharvBorkar/cheat-sheet.git ~/.claude/skills/cheat-sheet
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/AtharvBorkar/cheat-sheet.git "$HOME\.claude\skills\cheat-sheet"
```

If a Claude Code session is already open, run `/reload-skills` to pick up the new skill.

### Option 2: Claude Code (Project-local)

Run inside your target project directory to scope the skill to that repo only:

```bash
mkdir -p .claude/skills
git clone https://github.com/AtharvBorkar/cheat-sheet.git .claude/skills/cheat-sheet
```

### Option 3: Claude.ai (Web / Desktop)

1. Clone or download this repository as a ZIP containing the `cheat-sheet/` folder (make sure `cheat-sheet/` itself is the root of the archive, with `SKILL.md` inside it — not loose files at the ZIP root).
2. In Claude.ai, open **Settings → Capabilities** and make sure **Code Execution and File Creation** and **Skills** are enabled.
3. Under **Skills** (or **Customize → Skills**), upload the `.zip` file and toggle `cheat-sheet` **ON**.

> **Note:** To keep your local copy up to date later, run `git pull` inside the cloned `cheat-sheet` directory.

## Usage

### Using the Skill

Invoke the skill in Claude (or type `/cheat-sheet` in Claude Code) and provide a PDF, research paper, textbook chapter, or technical document, for example:

- *"Create a cheat sheet from `chapter4_scheduling.pdf`."*
- *"Summarize this RFC into a 1-page cheat sheet with an architecture diagram."*
- *"Make a mindmap and study checklist from these lecture notes."*

### GitHub Actions Integration

This repository includes a Claude Code GitHub Action in [.github/workflows/claude.yml](.github/workflows/claude.yml) that responds to `@claude` mentions in:

- Issue titles, bodies, and comments
- Pull request review comments and submitted reviews

To enable it in a fork or repository, add an `OPENROUTER_API_KEY` secret in **Settings → Secrets and variables → Actions**. The workflow routes requests through OpenRouter (`https://openrouter.ai/api`) using the `openrouter/free` model.

## Example

See [examples/sample_cheatsheet.md](examples/sample_cheatsheet.md) for a full sample generated from CS101 Operating Systems lecture notes on Process Scheduling, including its Mermaid mindmap:

```mermaid
flowchart LR
    A["Process Scheduling"] --> B["Scheduling Criteria"]
    A --> C["Algorithms"]
    A --> D["Common Issues"]

    B --> B1["CPU Utilization (Keep busy)"]
    B --> B2["Throughput (Jobs/sec)"]
    B --> B3["Turnaround & Waiting Time"]
    B --> B4["Response Time (Interactive)"]

    C --> C1["FCFS (Simple, Convoy Effect)"]
    C --> C2["SJF (Optimal avg wait, hard to predict)"]
    C --> C3["Round Robin (Fair, time quantum q)"]
    C --> C4["Priority (Preemptive / Non-preemptive)"]

    D --> D1["Convoy Effect (Short jobs stuck behind long)"]
    D --> D2["Starvation (Fixed via Aging)"]
```

## Contributing

To improve the skill instructions or output format, edit [SKILL.md](SKILL.md) and update [examples/sample_cheatsheet.md](examples/sample_cheatsheet.md) if the expected output structure changes.
           
Claude AI skill that converts PDFs and technical docs into 1-page cheat sheets with mind-maps and action items.
meowwww

## Usage

- Feed PDFs or technical docs into this skill to generate concise, one-page cheat sheets.
- The output includes key takeaways, mind-map-style visual summaries, and actionable next steps.
- Use the generated cheat sheets as quick-reference study aids or onboarding materials.
moeww moewww 

