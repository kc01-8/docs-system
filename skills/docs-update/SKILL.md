---
name: docs-update
description: Update an already-initialized project's DOCS/ and CLAUDE.md in place to the installed docs-system version — refreshes the system-owned rules and scaffolding, keeps all project content and local adaptations, and stamps the new version. Use after updating the plugin, or when /docs-check reports an old or missing docs-system version.
---

# docs-update — bring this project up to the installed version, in place

Projects own their docs; the system owns only the rules and scaffolding around them. This skill
updates the second without disturbing the first. **Never regenerate a file. Make the smallest edit
that carries the new wording.** For stale project content, use `/docs-check`.

## What the system owns

| File | System-owned text (template: `${CLAUDE_PLUGIN_ROOT}/templates/…`) |
|------|------|
| `DOCS/README.md` | version stamp, "Start here" table, "The files" list, "Maintenance rules", the credit line at the end (if the project took it out, leave it out) |
| `DOCS/CHANGELOG.md` | the header block, down to the first `---` |
| `DOCS/ROADMAP.md` | "How to use this" and the Status legend |
| `DOCS/ARCHITECTURE.md`, `MODULE_MAP.md`, `USER_MANUAL.md` | the quoted audience note under the title, and missing section headings |
| `CLAUDE.md` | "Read first" list, "Working together" bullets that come from the template |

Everything else is project content: hard rules, architecture text, module entries, changelog entries,
roadmap rows, commands, the remote, the manual. Do not edit it. `DOCS/archive/` is never touched.

## Procedure

### 1. Pre-flight
- No `DOCS/` → point at `/docs-init` and stop.
- Installed version: `version` in `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`. Project version:
  the `<!-- docs-system: X.Y.Z -->` stamp in `DOCS/README.md`; no stamp means before 1.2.0.
- Project newer than the plugin → stop: the plugin is what needs updating. Give the commands
  `claude plugin marketplace update docs-system` and `claude plugin update docs-system@docs-system`.
- Same version → still compare (step 2), but expect nothing.
- `git status --short -- DOCS CLAUDE.md`: if there are uncommitted edits, say so and ask before going on.
- Local mode: if `git check-ignore -q DOCS/README.md` succeeds, keep the "same pass" wording and the
  personal-worklist ROADMAP header. Git cannot undo edits to ignored files, so copy `DOCS/` and
  `CLAUDE.md` to a temporary folder first and tell the user where.

### 2. Compare
Compare each system-owned part with its template. Read only those parts, since the files can be large.
Sort every difference:
- **Missing**: the template has a rule, row or line that the project lacks → add it.
- **Outdated**: the project has older template wording → replace those lines.
- **Adapted**: the project changed it on purpose (`master` for `main`, an extra rule, a stricter
  limit, a section dropped as not applicable) → **keep it**, and carry over only what is new around it.
- **Unsure** whether outdated or adapted → keep it and list it as a question.

Rules keep the project's numbering if it has added its own: other files may cite rules by number.

### 3. Show the plan, then apply
- List the planned edits per file, plus what is kept as adapted. Apply once the user agrees, or straight
  away if they already said to (e.g. `/docs-update --yes`).
- Edit in place. Do not reflow or reorder text that is not changing.
- Set the stamp to the installed version, directly under the title of `DOCS/README.md`.
- If any wording changed, add a CHANGELOG entry at the top: `docs-system updated to X.Y.Z`, with one
  bullet per rule that changed.

### 4. Verify and finish
- `git diff -- DOCS CLAUDE.md` (local mode: diff against the copy) shows no removed project content and
  no `{{` left behind. Undo anything outside the table above.
- Running the skill again must find nothing to do.
- Suggest, but don't run unless asked, a commit: `Update docs-system to X.Y.Z`.
- Report: old → new version, edits made, adaptations kept, open questions.
