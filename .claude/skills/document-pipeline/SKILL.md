---
name: document-pipeline
description: >
  Write a polished Markdown guide, spec, README, SOP, or other long-form
  document. Use when the desired output is durable documentation rather than
  a cited research report. Triggers: write a guide, draft a spec, document
  this, README, SOP, how-to, design doc, long-form write-up.
---

# Document pipeline

Produce a polished Markdown document a reader can use without extra explanation.

## When to use

Use this skill when the user wants a guide, specification, README, runbook, proposal, or other long-form document. If the user wants findings with sources, use `research-pipeline`. If they want a generated image or `.mp4` video, use `media-pipeline`. If they want a prompt of the recent brainstorm for a clean instance, use `prompt-pipeline`.

## Steps

1. **Identify the document job.** Record audience, purpose, document type, required sections, tone, and length. Note facts or source material the user already provided.
2. **Collect the facts the document needs.** Read the relevant code, notes, or prior docs. If a required fact is missing, ask for it or mark it as `TODO` in the draft. Do not invent product behavior, APIs, or decisions.
3. **Outline before drafting.** Write headings that match how the reader will use the document. A how-to is ordered by task. A spec is ordered by behavior, interfaces, and constraints. A README is ordered by what a new reader needs first.
4. **Draft in Markdown.** Use short paragraphs, concrete steps, and examples. Define terms on first use. Prefer numbered steps for procedures and tables for mappings.
5. **Edit for use.** Remove repetition, vague advice, and filler. Check that a reader can follow every procedure without guessing. Make headings, lists, and code samples consistent.
6. **Save the file** and tell the user the path, the audience, and any open `TODO`s.

## Output

- **Format:** polished Markdown (`.md`).
- **Default location:** `outputs/docs/<document-slug>.md`. Use the path the user named if they named one. If the host project already has a docs convention (`README.md`, `docs/`, `specs/`), write there.
- **Filename:** lowercase words separated by hyphens, unless the project already uses a required name such as `README.md`.

### Default outlines

**Guide / how-to**

```markdown
# <Title>
## Who this is for
## Prerequisites
## Steps
## Verification
## Troubleshooting
```

**Spec**

```markdown
# <Title>
## Purpose
## Scope
## Requirements
## Behavior
## Interfaces
## Open questions
```

**README**

```markdown
# <Project>
## What it does
## Setup
## Usage
## Project layout
```

Adapt the outline to the user's requested structure when they provide one.

## Definition of done

- The document matches the requested type, audience, and purpose.
- Procedures are complete enough to follow.
- Claims about the project match the actual files or the user's source material.
- Open questions are listed as `TODO`s or in an Open questions section.
- The file is saved at the agreed path.

## Verification checklist

- [ ] Title, audience, and purpose are clear in the first screen of the document
- [ ] Every procedure has an ordered set of steps and a way to tell it worked
- [ ] Code, commands, paths, and names match the project or the user's material
- [ ] No placeholder text remains except explicit `TODO`s the user must fill
