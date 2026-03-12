# mise — Project Context

## Project Summary

`mise` (mise-en-place) is a lightweight framework for structuring LLM-coded projects with automatic context loading. It ensures LLMs read the right context before touching code, using plain Markdown files with no tooling or config formats.

Current status: v1 draft. Being applied to the `cleos` project as the first real-world adoption.

## Repository Layout

```
.mise/          framework rules for this repo (dogfoods itself)
templates/      starter templates for new projects adopting mise
.claude/
  commands/     Claude Code skills (mise-init)
CLAUDE.md       Claude entry point — imports .mise/rules.md
README.md       framework overview and adoption instructions
PROJECT-CONTEXT.md  this file
```

## Components

### Framework rules (`.mise/rules.md`)
The core LLM-agnostic rules: context loading protocol and staleness policy. This is what every adopting project gets a copy of. No `CONTEXT.md` needed — the file is the component.

### Templates (`templates/`)
Starter files for new projects. Includes `PROJECT-CONTEXT.md`, `CONTEXT.md`, `CLAUDE.md`, and `mise-rules.md`. No `CONTEXT.md` needed — each template is self-explanatory.

### `/mise-init` skill (`.claude/commands/mise-init.md`)
Claude Code skill that bootstraps a new project. Handles existing `CLAUDE.md` gracefully (prepends import if missing). Prints next-steps guidance on completion.

## Build & Test

No build step. This repo is pure Markdown.

Verification:
```
cat ~/src/cleos/CLAUDE.md          # should contain @.mise/rules.md
cat ~/src/cleos/.mise/rules.md     # should contain the context-loading rules
ls ~/src/mise/templates/           # should list all four templates
```

## Key Decisions

**Rules live in `.mise/rules.md`, not `CLAUDE.md`** — keeps the framework LLM-agnostic. `CLAUDE.md` is just a Claude-specific import shim; other LLMs load `.mise/rules.md` directly.

**`PROJECT-CONTEXT.md` not `CONTEXT.md` at root** — distinguishes the root map (whole-project knowledge) from component-level files. Avoids ambiguity when an LLM is scanning for context files.

**No upfront scaffolding of sub-component `CONTEXT.md` files** — create them as components are built. Empty placeholder files add noise.

**`/mise-init` as distribution mechanism** — drop one file into `.claude/commands/`, run once, done. No install step.

## Conventions

- Templates use HTML comments (`<!-- ... -->`) for placeholder instructions — they render as invisible in Markdown but are visible in editors.
- Rules are imperative and numbered — LLMs follow numbered lists reliably.
- Keep `rules.md` short enough to fit on one screen.

## In-Progress Work

- Applied to `cleos` as first real adoption (v1 validation)

## Open Questions

- Should `/mise-init` offer to scaffold `CONTEXT.md` files for existing subdirectories?
- Is `templates/mise-rules.md` the right name, or should it mirror the target path (`.mise/rules.md`)?
