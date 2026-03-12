Initialize the current project with the mise context framework.

## Steps

1. **Check for existing mise setup**
   - If `.mise/rules.md` already exists, warn the user and ask before overwriting.

2. **Create `.mise/rules.md`** with this exact content:

```markdown
# Mise Framework Rules

## Context Loading

When starting any planning or coding task:
1. Search the project root for `PROJECT-CONTEXT.md` and read it fully.
   - If it does not exist, note its absence and suggest running `/mise-init` before proceeding.
2. Using the component map in `PROJECT-CONTEXT.md`, identify which sub-components are relevant to the task.
3. Load the `CONTEXT.md` files for those sub-components before examining code.
4. Scope your code exploration to what the context files indicate is relevant.

## Keeping Context Current

After completing any change that adds new behavior, changes a public interface, or would otherwise require new documentation — update the relevant `CONTEXT.md` or `PROJECT-CONTEXT.md` before closing the task. Bug fixes and minor tweaks do not require context updates.
```

3. **Create or update `CLAUDE.md`**
   - If `CLAUDE.md` does not exist, create it with:
     ```
     @.mise/rules.md

     ## Project-Specific Instructions

     <!-- Add any Claude-specific instructions for this project here -->
     ```
   - If `CLAUDE.md` already exists and does not contain `@.mise/rules.md`, prepend `@.mise/rules.md` followed by a blank line to the top of the file.
   - If it already contains `@.mise/rules.md`, leave it unchanged.

4. **Create `PROJECT-CONTEXT.md`** (only if it does not already exist) with this template:

```markdown
# [Project Name] — Project Context

## Project Summary

<!-- What is this project? Why does it exist? What is its current status? -->

## Repository Layout

<!-- Top-level directory map with one-line descriptions. -->

## Components

<!-- Key components, what each owns, its boundaries, and a pointer to its CONTEXT.md. -->

## Build & Test

<!-- How to build, run, and test the project. Commands, toolchain, environment setup. -->

## Key Decisions

<!-- Architectural decisions with rationale. -->

## Conventions

<!-- Naming, code style, patterns to follow or avoid. -->

## In-Progress Work

<!-- Current focus, known issues, what's being actively worked on. -->

## Open Questions

<!-- Unresolved design questions. Remove entries when resolved. -->
```

5. **Print next steps** to the user:
   - Fill in `PROJECT-CONTEXT.md` with your project's details (summary, layout, components, build instructions, key decisions, conventions).
   - As you build out sub-components, add `CONTEXT.md` files to their directories. Use the template at `mise/templates/CONTEXT.md` or ask Claude to scaffold one.
   - Commit these files alongside your code — context drift is the main failure mode.
