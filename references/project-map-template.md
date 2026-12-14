# Project map template

Use this when creating or materially restructuring a project's navigation document. Replace the example fields with verified facts; omit irrelevant sections. Do not invent entry points or mark planned work as implemented.

```markdown
# Project map: <project name>

Updated: <date>. This document explains where to find the current implementation, instructions, source material, and history.

## Purpose and current state

<What the project does; which implementation is current; material unfinished work.>

## Start here

| Document | Purpose | When to read | Status |
|---|---|---|---|
| <main instructions> | Project rules and constraints | Before changes | Current |
| <context document> | Decisions and unfinished work | Before substantial work | Current |
| <implementation README> | Architecture and operating commands | Before code/runtime work | Current |
| <session log> | Performed work and validation | When tracing recent changes | History |

## Main directories

| Path | Purpose | Entry point / section map | Status |
|---|---|---|---|
| <active code directory> | <actual role> | <relative README link> | Current |
| <documentation directory> | <actual role> | <section map> | Current |
| <source material directory> | <actual role and access restriction> | <section map> | <verified status> |
| <archive directory> | Previous versions and recovery material | <archive map> | Archive |

## Implementation and operation

- Current implementation: <path and verified entry point>.
- Startup/build/check instructions: <link to the maintained runbook>.
- Public assets versus private sources: <actual boundary>.
- Nested projects/repositories: <list only if present>.

## Important documents by task

| Task | Read first | Scope / language / market | Status |
|---|---|---|---|
| <actual task area> | <relative link> | <relevant scope> | <current / history / planned / unfinished> |

## Archives and path changes

- Backups: <path and preservation policy>.
- Working historical previews: <path and opening instructions>.
- Previous implementation: <path; explain whether it is still runnable>.
- Migration ledger: <relative link with old-to-new paths>.

## Maintenance

- Place new significant objects in the existing appropriate area.
- Update this map and affected section READMEs after significant additions, moves, renames, or purpose changes.
- Keep current decisions in the context document and performed actions in the session log.
- Update the existing Markdown inventory if the document set changes.
- Do not add every temporary log or image here; link the containing section.
```

Prefer valid relative links inside the repository. For an explicitly external shared resource, give its actual location and explain its role; do not make the project appear self-contained when it is not. Never put passwords or tokens in navigation documents.

The migration ledger is separate from the map. A useful minimal ledger has: batch/status, original path, destination path, object type, relevant preservation check, dependent paths repaired, and rollback notes. Record incomplete operations clearly, not as completed entries.
