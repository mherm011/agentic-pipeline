---
name: edit-pipeline
description: >
  Implement features, fixes, scripts, or refactors and verify the result.
  Use when the desired output is working code changes. Triggers: implement,
  fix, bug, refactor, add a feature, write a script, patch, debug, edit code,
  code change.
---

# Edit pipeline

Produce working code changes and verify them. Do not stop at a plan or an unverified patch.

## When to use

Use this skill when the user wants software changed or created: a feature, bug fix, script, refactor, test, or configuration that must run. If the user wants a generated image or `.mp4` video, use `media-pipeline`. If they want a prompt of the recent brainstorm for a clean instance, use `prompt-pipeline`.

## Steps

1. **Restate the change.** Write the intended behavior, the files or area likely involved, and any constraints the user gave (language, framework, API, deadline, "do not touch X").
2. **Inspect before editing.** Read the relevant code, tests, and project docs. Identify existing patterns, entry points, and how the project is built and tested. If the repo has its own `AGENTS.md` or contributing notes, follow those for style and commands.
3. **Plan the smallest complete change.** List the files to add or edit and the verification you will run. If a requirement is missing and guessing would change the design, ask one focused question. Otherwise proceed with a stated assumption.
4. **Implement.** Match existing style, naming, and structure. Keep the diff limited to the request. Do not add unrelated refactors, drive-by formatting, or unused helpers.
5. **Verify.** Run the project's real checks, in this order when they exist:
   - targeted tests for the changed behavior
   - the broader test suite if the change can affect it
   - lint, typecheck, or build commands the project already uses
   If no test runner exists, run the script or a minimal reproduction that proves the new behavior. For a user-visible web change, exercise the affected flow in the browser when browser tools are available.
6. **Fix failures you caused.** Re-run the same checks after each fix. If a failure is pre-existing and unrelated, leave it and report it.
7. **Report.** Summarize what changed, why, how it was verified, and any remaining risk or follow-up.

## Output

- **Format:** working source changes in the project, plus a short verification report in the reply.
- **Location:** edit the existing project files. Put new scripts where the project already keeps similar files. If there is no project layout, create the files the user named; otherwise use a clear path such as `scripts/<name>` or `src/<name>`.
- **Do not** leave the only copy of the solution in chat when the user asked for a code change.

## Definition of done

- The requested behavior is implemented.
- The change follows the surrounding code's conventions.
- Verification was actually run, and the results are reported with the command used.
- No unrelated files were modified.
- Known limitations are stated plainly.

## Verification checklist

- [ ] Reproduced the bug or confirmed the missing behavior before the fix, when feasible
- [ ] Ran the relevant test, script, lint, typecheck, or build command
- [ ] Checked the main success path and at least one failure or edge path the change touches
- [ ] Confirmed the reply names the commands run and whether they passed
