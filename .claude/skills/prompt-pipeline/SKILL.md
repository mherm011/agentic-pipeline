---
name: prompt-pipeline
description: >
  Turn a chat brainstorm into a self-contained prompt for a clean instance.
  Use when the user wants a prompt of what was talked about, a handoff
  prompt, or instructions another fresh agent can follow with no prior
  chat. Triggers: give me a prompt, prompt of what we talked about, prompt
  for a clean instance, handoff prompt, write a prompt from this chat.
---

# Prompt pipeline

Produce a prompt the user can paste into a clean instance. The clean instance has no memory of this chat, so the prompt must carry the goal, decisions, constraints, and expected output by itself.

This pipeline writes the prompt. It does not do the brainstormed work.

## When to use

Use this skill when the user asks for a prompt of the recent conversation, a handoff prompt, or a prompt to give a clean instance.

Stay in ordinary chat while the user is still brainstorming. Start this pipeline only after they ask for the prompt.

If the user wants the work itself done in this session, use the matching pipeline instead: `edit-pipeline`, `research-pipeline`, `document-pipeline`, or `media-pipeline`.

## Steps

1. **Confirm the handoff.** Record that the deliverable is a prompt for a clean instance. If the user named a topic, audience, or target instance, keep those constraints.
2. **Collect the source conversation.** Use the recent brainstorm in this chat. If the user named a topic or time range, use that slice. If several unrelated threads are equally recent and the target is unclear, ask which thread the prompt should cover.
3. **Extract the brief.** Pull out the goal, decisions already made, constraints, rejected options, open questions, files or paths mentioned, and the output the clean instance should produce. Keep the user's wording for hard requirements. Drop greetings, tool chatter, false starts, and superseded ideas unless a rejected option is itself a constraint.
4. **Separate settled from open.** Mark what the clean instance must follow and what it still needs to decide or ask. Do not invent decisions, files, permissions, or facts that the conversation did not establish.
5. **Write the prompt** using the structure below. Address the clean instance directly. Include enough context that it can start without this chat. Tell it the workspace or starting directory when the conversation named one.
6. **Save the file** and put the full prompt in the reply inside one copyable block. Tell the user they can paste that block into a clean instance.

## Output

- **Format:** a self-contained prompt in Markdown.
- **Default location:** `outputs/prompts/<topic-slug>.md`. Use the path the user named if they named one.
- **Filename:** lowercase words separated by hyphens.
- **Reply:** the full prompt in a fenced block, plus the saved path.

### Prompt structure

```markdown
# Task
<one clear job for the clean instance>

# Context
<what was discussed and why it matters>

# Decisions
<settled choices the clean instance must follow>

# Constraints
<limits, files, paths, tools, and things to leave alone>

# Open questions
<unresolved points, or "None">

# Expected output
<what the clean instance should produce and how to tell it is done>
```

Adapt the headings only when the user asked for a different prompt shape. Keep the prompt self-contained either way.

## Definition of done

- The prompt covers the requested brainstorm and can be understood with no prior chat.
- Settled decisions, constraints, and open questions are separated.
- The prompt does not invent requirements the conversation did not establish.
- The prompt asks the clean instance to do the work, and this session did not start that work unless the user also asked for it.
- The file is saved at the agreed path.
- The reply contains the full prompt in a copyable block.

## Verification checklist

- [ ] The source was the recent brainstorm, or the topic the user named
- [ ] A clean instance could act on the prompt without this chat
- [ ] Decisions match what the user actually settled
- [ ] Open questions are listed instead of guessed
- [ ] Secrets from the chat were left out
- [ ] The saved file matches the prompt in the reply
