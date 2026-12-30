# Agent guide: Reddit Plugin

ThreadScout for Reddit: a plugin that researches public threads with permalinks and posts only after approval. See [`README.md`](README.md).

## Commands

- Check: `python3 scripts/check.py`
- Tests: `npm test --prefix plugins/threadscout-for-reddit/server`

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Never post without the person approving the exact preview.
- `scripts/check.py` pins the plugin version: change both together.

## Folders

- `assets/`: Images used by the README.
- `plugins/`: The plugin that is shipped to users.
- `scripts/`: Structural checks for the plugin.

Each has its own `AGENTS.md`, as do their subfolders.

No `AGENTS.md` goes inside these folders:

- `plugins/threadscout-for-reddit/`: shipped to users as the plugin package.
