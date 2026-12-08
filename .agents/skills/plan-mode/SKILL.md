---
name: plan-mode
description: >-
  Use this skill when the user asks to plan a feature, enter plan mode, or design
  changes before editing any code in this repository.
---

# Plan Mode Skill

When this skill is active, **do not edit or create source files** until the user approves the plan.

## Steps
1. **Inspect First**: Read only the relevant files (`index.html`, `style.css`, `script.js`, assets) to understand the current state.
2. **Draft a Structured Plan**:
   - **Goal**: 1–2 sentences summarizing what will change.
   - **Files to Modify**: Exact list of files and what changes in each.
   - **Design & UX Impact**: Colors, layout, responsiveness, and accessibility notes.
   - **Verification Plan**: How the changes will be checked after implementation.
3. **Ask for Confirmation**: Present the plan concisely and wait for the user to approve or adjust it before making any edits.
