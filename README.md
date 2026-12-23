# Agentic Pipeline

A portable multi-pipeline workflow for AI coding agents. Drop this repository into a project, or use it as a standalone workflow repo. Grok Build and Claude Code both load it with no extra configuration.

The agent does not jump straight into the work. It first decides **what kind of output you want**, names the pipeline it chose, then follows that pipeline's skill until the work meets a definition of done.

## What it does

Every request is routed by **desired output**, not by topic:

| You want | Pipeline | Typical result |
| --- | --- | --- |
| A feature, fix, script, or refactor | `code-pipeline` | Working code changes plus verification |
| Findings on a topic | `research-pipeline` | Markdown report with sources |
| A guide, spec, README, or other long-form doc | `document-pipeline` | Polished Markdown document |
| Analysis, calculations, tables, or charts | `data-pipeline` | Data files plus a summary |
| An email, message, announcement, or reply | `communication-pipeline` | Ready-to-send text |

Greetings, status questions, and questions about this workflow itself are answered directly. They are not forced through a pipeline.

## How it works

Three layers stay separate on purpose:

1. **`AGENTS.md`** is the always-loaded router. It classifies the request, requires the agent to announce the pipeline, points at the matching skill, and defines the fallback when the request is ambiguous.
2. **`.claude/skills/<pipeline>/SKILL.md`** holds the detailed procedure for that pipeline: steps, output location, definition of done, and verification.
3. **`CLAUDE.md`** exists so Claude Code always loads the shared rules. It contains `@AGENTS.md`, which imports the router.

```text
Your request
    │
    ▼
AGENTS.md  ── classify by desired output
    │
    ├── announce pipeline + why
    │
    ▼
.claude/skills/<pipeline>/SKILL.md
    │
    ├── follow the steps
    ├── write the output
    └── check definition of done + verification
```

### Routing rules

- Classification uses the **primary deliverable**. "Research OAuth and then write a setup guide" is research first, then a document.
- If you name a pipeline, that pipeline is used.
- If a request needs more than one pipeline, they run in dependency order. The last requested artifact is the primary deliverable.
- Before any other work, the agent must state:
  - **Pipeline:** the chosen name
  - **Why:** one sentence naming the desired output type
- The agent then reads the matching `SKILL.md` in full and follows it. The router alone is not enough to do the work.

### Ambiguous requests

If two or more pipelines fit and the desired output is unclear, the agent stops and asks:

> Which output do you want: working code, a research report with sources, a polished document, data files plus a summary, or ready-to-send text?

It waits for your answer, then classifies again.

### Shared constraints

- Your path, format, audience, and constraints override skill defaults.
- A skill's definition of done is required, not optional.
- Secrets stay out of files, reports, and drafts.
- If a skill step conflicts with an explicit instruction from you, your instruction wins and the agent notes the deviation.

## Setup

No install step, package manager, or agent-specific config is required.

### Use this repo as the workspace

1. Clone the repository.
2. Open the clone in Grok Build or Claude Code.
3. Ask for the work you want.

```bash
git clone https://github.com/mherm011/agentic-pipeline.git
cd agentic-pipeline
```

Start the agent from the repository root so it can see `AGENTS.md`, `CLAUDE.md`, and `.claude/skills/`.

### Drop it into an existing project

Copy these paths into the project root:

```text
AGENTS.md
CLAUDE.md
.claude/skills/
```

If the project already has an `AGENTS.md` or `CLAUDE.md`, merge rather than overwrite:

- Keep this router's classification table, announcement rule, and fallback in the project's `AGENTS.md`.
- Keep `@AGENTS.md` in `CLAUDE.md` so Claude Code still imports the shared rules.
- Leave `.claude/skills/` in place. Both Grok Build and Claude Code read that directory.

Grok Build loads `AGENTS.md` directly. Claude Code loads `CLAUDE.md`, which imports `AGENTS.md`. Both tools discover skills in `.claude/skills/`.

## Usage

Ask in plain language. You do not need to name the pipeline, though you can.

**Code**

> Add a `--dry-run` flag to the export script and verify it with the existing tests.

**Research**

> Research current options for local LLM inference on Windows and write a sourced report.

**Document**

> Write a setup guide for new contributors.

**Data**

> Analyze `sales.csv` and tell me which region grew fastest last quarter.

**Communication**

> Draft a short Slack message telling the team the Friday deploy is postponed.

**Named pipeline**

> Use the research pipeline: compare SQLite and DuckDB for local analytics.

**Ambiguous on purpose**

> Help me with the onboarding process.

That last request could be a guide, a research report, or an email. The agent should ask which output you want before starting.

### What you should see

At the start of the work, the agent names the pipeline and the reason. Example:

```text
Pipeline: code-pipeline
Why: you asked for a working script change, so the deliverable is verified code.
```

If that announcement is missing, the router was not followed.

## Pipelines

Each skill is self-contained. The summaries below are for humans. The agent follows the full `SKILL.md`.

### code-pipeline

Use when the deliverable is working software: features, fixes, scripts, refactors, tests, or runnable configuration.

The agent restates the change, inspects the existing code, implements the smallest complete diff, then runs the project's real checks (tests, lint, typecheck, build, or a direct reproduction). The reply reports what changed and which commands passed.

Output stays in the project files. New scripts go where similar files already live, or at a path you name.

### research-pipeline

Use when the deliverable is an evidence-backed write-up: background research, option comparison, fact-finding, or a briefing.

The agent frames the question, gathers sources, separates evidence from inference, and saves a Markdown report. Default path: `outputs/research/<topic-slug>.md`.

The report includes the question, scope, summary, findings, conflicts and gaps, implications, and sources.

### document-pipeline

Use when the deliverable is durable documentation: a guide, spec, README, SOP, runbook, or proposal.

This is not the research pipeline. Research produces cited findings. Document produces a polished artifact a reader can follow. If a required fact is missing, the agent asks or marks `TODO` instead of inventing behavior.

Default path: `outputs/docs/<document-slug>.md`, unless the project already keeps docs in `README.md`, `docs/`, or `specs/`.

### data-pipeline

Use when the deliverable is numbers, cleaned data, tables, or charts.

The agent inspects the inputs, states the method and assumptions, writes derived files without overwriting the originals, sanity-checks totals and units, and saves `summary.md`. Default folder: `outputs/data/<analysis-slug>/`.

### communication-pipeline

Use when the deliverable is text you can send: email, chat, announcement, reply, or follow-up.

The agent drafts for the channel, checks names and facts against the brief, and returns ready-to-send text in chat. It saves a file only if you ask, at `outputs/communication/<slug>.md`. It does not send or post the message unless you explicitly ask it to.

## Project layout

```text
agentic-pipeline/
├── AGENTS.md                          # Router: classify, announce, load skill, fallback
├── CLAUDE.md                          # Imports AGENTS.md for Claude Code
├── README.md                          # Human guide to the system
└── .claude/
    └── skills/
        ├── code-pipeline/SKILL.md
        ├── research-pipeline/SKILL.md
        ├── document-pipeline/SKILL.md
        ├── data-pipeline/SKILL.md
        └── communication-pipeline/SKILL.md
```

When a pipeline writes files and you did not name a path, outputs land under `outputs/`. Code changes land in the host project.

## Extending the system

Add a pipeline without changing how the others work:

1. Create `.claude/skills/<new-pipeline>/SKILL.md`.
2. Give it frontmatter with `name` and `description`. The `name` must match the folder. The `description` should say what the pipeline produces and when to use it.
3. Include numbered steps, output format and location, definition of done, and verification.
4. Add one row to the classification table in `AGENTS.md`.
5. Keep the detailed procedure in the skill. Keep `AGENTS.md` limited to routing.

Do not copy pipeline procedures into `AGENTS.md` or `CLAUDE.md`. Those files stay short so every session loads the router without dragging every procedure into context.

## Compatibility notes

- **Grok Build** reads `AGENTS.md` and discovers skills in `.claude/skills/`.
- **Claude Code** reads `CLAUDE.md`. The `@AGENTS.md` import loads the shared router. Claude Code also discovers skills in `.claude/skills/`.
- Start the agent in the directory that contains these files. If you open a parent folder that is not this git repository, the nested skills may not load.
- Folder trust may be required before project rules and skills load.

## License

No license file is included yet. Add one before treating this repository as reusable open source.
