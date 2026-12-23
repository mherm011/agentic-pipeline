---
name: data-pipeline
description: >
  Analyze data, run calculations, or build tables and visualizations, then
  save data files plus a summary. Use when the desired output is numbers,
  cleaned data, charts, or an analysis. Triggers: analyze, calculate, CSV,
  spreadsheet, metrics, chart, plot, summarize this data, statistics.
---

# Data pipeline

Produce data files and a short summary. Show the method so the numbers can be checked.

## When to use

Use this skill when the user wants analysis, calculations, cleaning, aggregation, tables, or charts. If they only want a narrative document with no data files, use `document-pipeline`.

## Steps

1. **Define the question.** Write the decision or question the analysis must answer, the input data, the metrics, and any filters, units, or time range.
2. **Locate and inspect the data.** Read the files or sources the user named. Record row counts, columns, types, missing values, duplicates, and obvious quality issues before transforming anything.
3. **Choose a method.** Pick the calculation, aggregation, or model that answers the question. State assumptions (currency, timezone, inclusion rules, rounding). If the data cannot answer the question, stop and say what is missing.
4. **Compute.** Prefer a reproducible script or notebook over one-off mental math when the work is more than a few operations. Keep raw inputs unchanged. Write cleaned or derived data to new files.
5. **Sanity-check.** Recompute key totals another way, check units, confirm filters, and look for impossible values (negative counts, percentages over 100, empty joins).
6. **Visualize only if it helps.** Create a chart when a comparison or trend is the point. Label axes, units, and the data source. Save the chart as an image or as a file the user can open.
7. **Write the summary and save outputs.** Lead with the answer, then the method, then caveats.

## Output

- **Format:** data files (CSV, JSON, or the format the user requested) plus `summary.md`. Add chart images when a visualization was produced. Keep the analysis script when one was used.
- **Default location:** `outputs/data/<analysis-slug>/` containing:
  - `summary.md`
  - derived data files
  - charts, if any
  - the script, if one was written
- Use the path the user named if they named one. Never overwrite the original source data unless the user explicitly asked to.

### Summary structure

```markdown
# <Analysis title>

## Question
## Answer
## Method
## Results
## Data quality and caveats
## Files
```

In **Files**, list each output path and what it contains.

## Definition of done

- The question, inputs, and method are stated.
- Derived data files are saved and readable.
- Key numbers in the summary match the data files.
- Caveats, exclusions, and data-quality issues are listed.
- Original source files are unchanged unless the user asked to modify them.

## Verification checklist

- [ ] Input row counts and filters are recorded
- [ ] Totals, rates, and units were cross-checked
- [ ] Summary figures match the saved data files
- [ ] Output paths are listed in `summary.md`
- [ ] Charts, if any, have titles, axis labels, and units
