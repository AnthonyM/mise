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
