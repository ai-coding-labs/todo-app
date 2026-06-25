# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

Open `index.html` directly in a browser — no build step, server, or package manager required.

## Git Conventions
### Branching
feature/add-job-filter-sidebar         # New features
fix/employer-route-redirect-loop       # Bug fixes
docs/update-readme                     # Documentation only

Branch off main for all new work
Keep branches short-lived; open a PR when ready
Delete branches after merging

## Commit Messages
Follow Conventional Commits:

feat: add saved jobs count to navbar
fix: correct role guard on employer routes
docs: update README with localStorage keys

Use present tense, lowercase, no period at the end
Keep the subject line under 72 characters
Add a body for non-obvious changes

### Pull Requests
PR title should match the commit message format
Include a summary and test plan in the PR description
Target main as the base branch


## Architecture

The entire app lives in a single file: `index.html`. It is structured as:

- **Styles** — inline `<style>` block with CSS custom to this app (no framework)
- **HTML** — static shell with a few key DOM anchor points (`#todo-input`, `#todo-list`, `#footer`, `.filters`)
- **Script** — vanilla JS at the bottom of the file managing all state and rendering

### State model

State is held in three module-level variables:

- `todos` — array of `{ id, text, done, createdAt }` objects
- `filter` — one of `'all'`, `'active'`, `'completed'`
- `editingId` — the `id` of the todo currently being edited inline, or `null`

`localStorage` (key `todos-v1`) is the only persistence layer. `load()` reads on startup; `save()` writes after every mutation.

### Rendering

The app uses a single `render()` function that fully rebuilds `#todo-list` on every state change — no virtual DOM or diffing. All event listeners are attached fresh on each render for todo items.
