# Agentic Pipeline

A portable multi-pipeline workflow for AI coding agents. Drop this repository into a project, or use it as a standalone workflow repo. Grok Build and Claude Code both load it with no extra configuration.

The agent does not jump straight into the work. It first decides **what kind of output you want**, names the pipeline it chose, then follows that pipeline's skill until the work meets a definition of done.

## What it does

Every request is routed by **desired output**, not by topic:

| You want | Pipeline | Typical result |
| --- | --- | --- |
| A feature, fix, script, or refactor | `edit-pipeline` | Working code changes plus verification |
| Findings on a topic | `research-pipeline` | Markdown report with sources |
| A guide, spec, README, or other long-form doc | `document-pipeline` | Polished Markdown document |
| A generated image, social video edit, or `.mp4` video | `media-pipeline` | Image files and/or a finished `.mp4` |
| A prompt of the recent brainstorm, for a clean instance | `prompt-pipeline` | A self-contained prompt you can paste into a fresh chat |

Greetings, status questions, and questions about this workflow itself are answered directly. They are not forced through a pipeline. Open brainstorming also stays in chat. When you ask for a prompt of what was talked about, the agent uses `prompt-pipeline`.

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

> Which output do you want: working code edits, a research report with sources, a polished document, an image, social video edit, or .mp4 video, or a prompt for a clean instance?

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

Image and video generation need the session's media tools (`GenerateImage` and `GenerateVideo`). If those tools are not available, `media-pipeline` stops and says so instead of faking a file.

## Usage

Ask in plain language. You do not need to name the pipeline, though you can.

**Edit**

> Add a `--dry-run` flag to the export script and verify it with the existing tests.

**Research**

> Research current options for local LLM inference on Windows and write a sourced report.

**Document**

> Write a setup guide for new contributors.

**Image**

> Generate a 16:9 illustration of a small workshop at dusk, warm practical lights.

**Social video edit**

> Make a TikTok-style edit: two friends sprint through a neon night market, whip-pans, fast cuts, hyped vibe, 20 seconds. Use the song file I attached.

Attach the song or clip audio you want on the video. If you say nothing about audio, the agent asks whether the cut should be silent or what sound to use. If you name a song or clip and attach nothing, the agent asks you to attach that file.

**Short clip**

> Make a 6-second .mp4 of a paper boat drifting across a rain puddle, slow push-in. Silent.

**Prompt from a brainstorm**

Brainstorm in chat first. When the idea is ready to hand off, ask:

> Give me a prompt of what we talked about, for a clean instance.

The agent writes a self-contained prompt from the recent conversation. Paste that prompt into a new chat that does not have this history.

**Named pipeline**

> Use the media pipeline: make a square app icon, then a short .mp4 that animates it.

**Ambiguous on purpose**

> Help me with the onboarding process.

That last request could be a guide, a research report, or a code change. The agent should ask which output you want before starting.

### What you should see

At the start of the work, the agent names the pipeline and the reason. Example:

```text
Pipeline: media-pipeline
Why: you asked for a social .mp4 video edit, so the deliverable is a generated clip.
```

If that announcement is missing, the router was not followed.

## Pipelines

Each skill is self-contained. The summaries below are for humans. The agent follows the full `SKILL.md`.

### edit-pipeline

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

### media-pipeline

Use when the deliverable is a generated still image or a video. Images and `.mp4` videos share this one pipeline. The main video use is a short-form social edit for TikTok, Reels, and Shorts: you describe a scene with people, characters, places, pacing, and vibe, and the agent turns that into a finished `.mp4`.

Still images stay in this pipeline. The agent captures the brief, checks that image and video tools are available, generates the stills, then verifies the saved files. Exact charts, tables, and labeled diagrams are built in code through `edit-pipeline`, because generative models are unreliable at exact text and numbers.

Video defaults, unless you ask otherwise:

- Aspect ratio: `9:16`
- Length: 15–30 seconds
- Output: one `.mp4`
- Style: hype social-native pacing: fast cuts, one shared grade, and shot-to-shot transitions

Other aspect ratios, resolutions, and lengths are available when you ask.

For a social edit, the agent:

1. Captures the scene, subjects, places, mood, length, aspect ratio, on-screen text, and audio.
2. Stops and asks if you said nothing about audio.
3. Looks at similar public social edits for cut rate, transitions, grade, hook length, and energy, then builds an original cut from your description.
4. Looks up public visual references for each named real person or character, learns the appearance, and generates original shots that stay consistent with that look.
5. Generates source clips, then recuts them into short montage beats. Exact logos, numerals, and graphic moves are built in code.
6. Grades every shot to the look named in the brief, transitions neighboring shots into each other, assembles one `.mp4`, and keeps working files under `outputs/media/video/`.
7. Adds background audio from files you attach, using the energy section that matches the brief rather than the start of a long song by default.
8. Syncs cuts, transitions, and text hits to beats or clear audio accents when the audio is rhythmic, and lands the payoff on the energy jump.
9. Verifies the final file and replies with the path.

What you need to attach:

- A song: attach the song file. The agent will not download it.
- A specific clip, streamer audio, or other non-song sound: attach that file.
- Images you want used as-is in the edit: attach those images.
- Nothing, if you only described people or characters. The agent researches public references to learn the look and generates original shots. It does not paste found photos into the final video unless you attached those images.

If you ask for a song or a specific clip and attach nothing, the agent asks you to attach the file. If you say nothing about audio, it asks whether the video should be silent or what sound to use.

Default paths:

- Images: `outputs/media/images/<slug>.<ext>`
- Final video: `outputs/media/video/<slug>.mp4`
- Working files: `outputs/media/video/<slug>/`

A short single-clip request can still produce one `.mp4` from one generation. A social edit generates source clips, recuts them into fast beats, applies one shared grade, transitions the shots, and assembles one `.mp4` with FFmpeg.

### prompt-pipeline

Use when you have been brainstorming in chat and want a prompt that captures that discussion for a clean instance.

The agent stays in ordinary chat while you brainstorm. After you ask for the prompt, it pulls the recent conversation, separates settled decisions from open questions, and writes a prompt the next instance can follow with no prior chat. It does not start the brainstormed work unless you also ask for that work.

The reply contains the full prompt in a copyable block. Default save path: `outputs/prompts/<topic-slug>.md`.

## Project layout

```text
agentic-pipeline/
├── AGENTS.md                          # Router: classify, announce, load skill, fallback
├── CLAUDE.md                          # Imports AGENTS.md for Claude Code
├── README.md                          # Human guide to the system
└── .claude/
    └── skills/
        ├── edit-pipeline/SKILL.md
        ├── research-pipeline/SKILL.md
        ├── document-pipeline/SKILL.md
        ├── media-pipeline/SKILL.md
        └── prompt-pipeline/SKILL.md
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
- `media-pipeline` needs image and video generation tools in the session. Grok Build can provide `GenerateImage` and `GenerateVideo`. If a session lacks them, the agent reports that and does not invent a substitute file.

## License

No license file is included yet. Add one before treating this repository as reusable open source.
