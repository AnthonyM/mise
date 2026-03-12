# mise

*mise-en-place* — a framework for structuring LLM-coded projects with automatic context loading.

Named after the chef's practice of preparing everything before you start cooking: mise ensures your LLM has the right context loaded before it touches your code.

---

## What it does

When an LLM starts a task in a mise-enabled project, it:

1. Reads `PROJECT-CONTEXT.md` at the root — a structured map of the whole project
2. Identifies which sub-components are relevant to the task
3. Loads those sub-components' `CONTEXT.md` files
4. Then examines actual code, scoped to what context says matters

This keeps the LLM grounded in your project's architecture, decisions, and conventions — without loading everything upfront.

---

## Adoption

The fastest way to add mise to a project is with the `/mise-init` skill.

1. Copy `.claude/commands/mise-init.md` from this repo into your project's `.claude/commands/` directory.
2. Open Claude Code in your project and run `/mise-init`.
3. Fill in the generated `PROJECT-CONTEXT.md`.

Done. The skill scaffolds `.mise/rules.md`, `CLAUDE.md`, and `PROJECT-CONTEXT.md` for you.

### Manual setup

If you prefer to set up manually:

```
your-project/
├── CLAUDE.md                  # @.mise/rules.md + any project-specific Claude instructions
├── PROJECT-CONTEXT.md         # project domain knowledge (you fill this in)
└── .mise/
    └── rules.md               # the framework rules (copy from mise/templates/mise-rules.md)
```

Add `CONTEXT.md` files to sub-directories as you build them out. See `templates/CONTEXT.md` for the structure.

---

## Files

| File | Purpose |
|------|---------|
| `.mise/rules.md` | The framework rules — LLM-agnostic, loaded via `CLAUDE.md` |
| `CLAUDE.md` | Claude Code entry point — imports `.mise/rules.md` |
| `PROJECT-CONTEXT.md` | Root-level project knowledge |
| `CONTEXT.md` (in subdirs) | Component-level knowledge |
| `templates/` | Starter templates for all of the above |
| `.claude/commands/mise-init.md` | `/mise-init` skill for bootstrapping new projects |

---

## LLM compatibility

The rules live in `.mise/rules.md` — plain Markdown, no Claude-specific syntax. `CLAUDE.md` is just a shim that imports them via Claude Code's `@file` syntax. Other LLMs can load `.mise/rules.md` directly through their own context mechanism.

---

## Philosophy

- **Zero magic.** Plain Markdown files. No config format, no CLI, no build step.
- **Dogfoods itself.** This repo uses mise for its own development.
- **Minimal.** The rules fit on one screen. The templates are starting points, not contracts.
- **LLM-agnostic.** The framework layer works with any LLM; the import shim is Claude-specific.
