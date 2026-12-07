# OpenCode config

This folder holds my personal, shareable OpenCode setup.

## Local configuration

Work-specific settings are kept out of this repo. They live in the system config folder, which OpenCode loads for every session alongside this one:

    /Library/Application Support/opencode/
    ├── opencode.json   # work providers and MCP servers
    ├── skills/         # work-only skills
    └── commands/       # work-only commands

OpenCode merges that file with `opencode.json` here. When both set the same key, the system file wins.

### Setting it up on a new machine

    sudo mkdir -p "/Library/Application Support/opencode"
    sudo chown "$USER" "/Library/Application Support/opencode"

Then add `opencode.json`, `skills/` and `commands/` there. Nothing in that folder is tracked by git.
