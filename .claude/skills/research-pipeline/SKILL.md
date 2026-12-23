---
name: research-pipeline
description: >
  Research a topic and write a structured Markdown report with sources.
  Use when the desired output is findings, a literature or market scan, a
  comparison, or an evidence-backed briefing. Triggers: research, investigate,
  look up, compare sources, what is known about, briefing with citations.
---

# Research pipeline

Produce a well-structured Markdown report grounded in sources. Separate evidence from inference.

## When to use

Use this skill when the user wants to understand a topic and keep a cited write-up: background research, option comparison, fact-finding, or a briefing.

## Steps

1. **Frame the question.** Write the research question, scope, audience, and any constraints (time range, geography, products, "primary sources only"). If the question is too broad to answer usefully, narrow it and state the narrowed scope.
2. **List what must be answered.** Break the question into 3–7 sub-questions. These become the report sections.
3. **Gather sources.** Prefer primary and official sources: docs, papers, standards, filings, vendor pages, datasets. Use reputable secondary sources for context. Record title, URL or citation, publisher, and date for each source you rely on.
4. **Read and extract.** For each sub-question, note the claim, the source, and whether the source is current. Flag conflicts between sources instead of silently picking one.
5. **Check the weak points.** Verify names, numbers, dates, and version-specific claims. If a key fact cannot be confirmed, say so. Do not invent citations, quotes, or statistics.
6. **Write the report** using the structure below.
7. **Save the file** and give the user the path plus a 3–5 sentence summary of the findings.

## Output

- **Format:** Markdown report.
- **Default location:** `outputs/research/<topic-slug>.md`. Use the path the user named if they named one. If the host project already keeps research under `docs/` or `research/`, use that convention.
- **Filename:** lowercase words separated by hyphens, no dates unless the user asked for a dated snapshot.

### Report structure

```markdown
# <Title>

## Question
## Scope
## Summary
## Findings
### <Sub-question 1>
### <Sub-question 2>
## Conflicts and gaps
## Implications
## Sources
```

In **Findings**, lead each section with the answer, then the supporting evidence. In **Sources**, list every cited source as a numbered or bulleted entry with title, publisher or author, date if known, and URL.

## Definition of done

- The research question and scope are explicit.
- Each major claim is tied to a source or marked as inference.
- Conflicts, missing data, and uncertainty are listed.
- The report is saved at the agreed path.
- The user can act on the summary without rereading every source.

## Verification checklist

- [ ] Every URL or citation in the report was actually consulted
- [ ] Numbers, dates, and product or version names match the sources
- [ ] No source is listed that the findings do not use
- [ ] The summary matches the findings and does not overclaim
