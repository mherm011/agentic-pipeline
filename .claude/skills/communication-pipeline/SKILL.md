---
name: communication-pipeline
description: >
  Draft ready-to-send emails, messages, announcements, or replies. Use when
  the desired output is text the user can send as-is. Triggers: write an
  email, draft a reply, announcement, Slack message, outreach, follow-up,
  apology, status update to send.
---

# Communication pipeline

Produce ready-to-send text. Match the audience, channel, and purpose. Do not send anything unless the user explicitly asked you to send it.

## When to use

Use this skill when the user wants an email, chat message, announcement, reply, follow-up, or similar outbound text. If they want a long guide or spec, use `document-pipeline`.

## Steps

1. **Capture the send brief.** Record audience, channel (email, Slack, SMS, announcement), purpose, desired action, tone, length, and any facts that must appear. If this is a reply, read the original message first.
2. **Collect the facts.** Use only names, dates, numbers, and commitments the user provided or that you verified in project files. If a required fact is missing, ask for it or leave a clearly marked `[NEED: ...]` placeholder. Do not invent promises, titles, or figures.
3. **Draft for the channel.**
   - Email: subject line, greeting, short body, clear ask, sign-off.
   - Chat: no subject; first line states the point; keep it scannable.
   - Announcement: what changed, who is affected, what to do, where to ask questions.
   - Reply: answer the original ask first, then add only necessary context.
4. **Edit for sending.** Cut filler, hedging, and internal notes. Check tone against the audience. Make the requested action obvious. Keep one primary ask unless the user requested a list.
5. **Deliver the draft.** Show the ready-to-send text in the reply. Save a copy only if the user asked to keep a file.

## Output

- **Format:** ready-to-send plain text or Markdown, matching the channel. Include a subject line for email.
- **Default location:** the chat reply, so the user can copy it. If the user asks to save it, write `outputs/communication/<slug>.md`.
- **Do not** send, post, or submit the message unless the user explicitly requested sending.

### Email shape

```text
Subject: <specific subject>

Hi <Name>,

<Purpose in the first sentence.>

<Necessary context.>

<Clear ask or next step.>

<Sign-off>
<Name>
```

## Definition of done

- The draft can be sent with no further rewriting, aside from filling marked placeholders.
- Audience, purpose, and ask are clear.
- Facts match the brief.
- Tone fits the channel and relationship.
- Nothing was sent unless the user asked for sending.

## Verification checklist

- [ ] Names, dates, numbers, and links were checked against the brief
- [ ] The first lines state why the message exists
- [ ] The requested action is explicit
- [ ] Placeholders, if any, are marked `[NEED: ...]`
- [ ] The draft contains no internal reasoning or agent notes
