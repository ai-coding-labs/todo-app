# Todo App

A lightweight, single-file todo app that runs entirely in the browser with no dependencies.

## Features

- Add, edit, and delete todos
- Mark todos as complete with a checkbox
- Double-click a todo to edit it inline
- Filter by **All**, **Active**, or **Completed**
- Item counter showing how many tasks remain
- Clear all completed todos at once
- Persists todos across page reloads using `localStorage`

## Usage

Open `index.html` directly in any modern browser — no build step or server required.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Add a new todo / confirm edit |
| `Escape` | Cancel edit |

## Storage

Todos are saved to `localStorage` under the key `todos-v1`. Clearing browser storage will reset the list.
