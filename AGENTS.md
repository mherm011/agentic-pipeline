# Agent workflow router

This file is the always-loaded router for a portable multi-pipeline agent system. Classify every request, load one skill, then follow that skill strictly.

## Classify by desired output

Choose the pipeline from the **primary deliverable**, not from the topic.

| Desired output | Pipeline | Skill |
| --- | --- | --- |
| Working code: features, fixes, scripts, or refactors | `edit-pipeline` | `.claude/skills/edit-pipeline/SKILL.md` |
| A researched Markdown report with sources | `research-pipeline` | `.claude/skills/research-pipeline/SKILL.md` |
| A guide, spec, doc, or other polished long-form Markdown | `document-pipeline` | `.claude/skills/document-pipeline/SKILL.md` |
| A generated image, illustration, social video edit, animation, clip, or `.mp4` video | `media-pipeline` | `.claude/skills/media-pipeline/SKILL.md` |
| A prompt of the recent brainstorm, for a clean instance | `prompt-pipeline` | `.claude/skills/prompt-pipeline/SKILL.md` |

Rules:

- If the user names a pipeline, use that pipeline.
- If the request needs more than one pipeline, run them in dependency order. The last requested artifact is the primary deliverable. Example: research a topic, then write a guide → `research-pipeline`, then `document-pipeline`.
- Greetings, status questions, and questions about this workflow system can be answered directly. Do not force a pipeline.
- Open brainstorming stays in chat. When the user asks for a prompt of what was talked about, use `prompt-pipeline`.

## Announce, then load the skill

Before any other work, state:

- **Pipeline:** `<name>`
- **Why:** one sentence naming the desired output type

Then read the matching `SKILL.md` in full and follow it. Do not start the work from this router alone.

## Ambiguous requests

If two or more pipelines fit and the desired output is unclear, stop and ask one question:

> Which output do you want: working code edits, a research report with sources, a polished document, an image, social video edit, or .mp4 video, or a prompt for a clean instance?

Wait for the answer, then classify again.

## Shared constraints

- Prefer the user's path, format, audience, and constraints over skill defaults.
- Do not skip a skill's definition of done.
- Keep secrets out of files, reports, and drafts.
- If a skill step conflicts with an explicit user instruction, follow the user and note the deviation.

## Extending the system

1. Create `.claude/skills/<new-pipeline>/SKILL.md` with `name` and `description` frontmatter, numbered steps, output format and location, definition of done, and verification.
2. Add one row to the classification table above.
3. Keep detailed procedure in the skill. Keep this router limited to classification, announcement, fallback, and the table.

Do not copy pipeline procedures into `AGENTS.md` or `CLAUDE.md`. Both Grok Build and Claude Code load `.claude/skills/` with no extra configuration.
