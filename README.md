# Playwright MCP Skill for Cursor AI

A skill that teaches Cursor's AI agent how to use the Playwright MCP server for browser automation — testing web apps, verifying UI changes, filling forms, checking console errors, and taking screenshots.

## What's Included

| File | Purpose |
|------|---------|
| `SKILL.md` | Complete tool reference, workflows, best practices, and troubleshooting |

## Key Features

- **Full tool reference** — all 22 Playwright MCP tools with parameters and descriptions
- **Core workflow pattern** — Snapshot → Identify → Act → Verify
- **Testing workflows** — deployed apps, local dev servers, debugging blank pages, multi-tab
- **Form filling patterns** — single fields, multi-field batch, submit handling
- **Console & network debugging** — catch React crashes, API failures, JS errors
- **Screenshot strategies** — full-page, element-specific, visual verification
- **Troubleshooting guide** — 10 common issues with fixes

## Installation

### Option A: Personal skill (available across all your projects)

```bash
git clone https://github.com/CheeYuTan/playwright-mcp-skill.git ~/.cursor/skills/playwright-mcp
```

After cloning, your directory should look like:

```
~/.cursor/skills/
└── playwright-mcp/
    └── SKILL.md
```

### Option B: Project skill (shared with your team via the repo)

```bash
cd your-project
mkdir -p .cursor/skills
git clone https://github.com/CheeYuTan/playwright-mcp-skill.git .cursor/skills/playwright-mcp
```

### Option C: Just copy the file

```bash
mkdir -p ~/.cursor/skills/playwright-mcp
curl -o ~/.cursor/skills/playwright-mcp/SKILL.md \
  https://raw.githubusercontent.com/CheeYuTan/playwright-mcp-skill/main/SKILL.md
```

## Prerequisites

You need the Playwright MCP server configured in Cursor:

1. Open **Cursor Settings** → **MCP**
2. Add a new MCP server:
   - **Name**: `playwright`
   - **Command**: `npx @anthropic-ai/mcp-playwright`
3. Restart Cursor

If you get a "browser not installed" error, the agent will automatically call `browser_install` to fix it.

## Usage Examples

Once installed, just ask the agent in natural language:

- *"Test my app at localhost:3000 and check for console errors"*
- *"Take a screenshot of the deployed app"*
- *"Fill in the login form and submit"*
- *"Click the Approve button and verify the next page loads"*
- *"Check if there are any failed network requests"*
- *"Debug why the page is showing blank"*

The agent will automatically follow the Snapshot → Identify → Act → Verify pattern.

## What Problems This Solves

Without this skill, the agent will:
- Try to click elements without taking a snapshot first (fails because no `ref`)
- Not check console errors after page loads (misses React crashes)
- Use screenshots when it should use snapshots for interaction
- Not wait for dynamic content in SPAs

With this skill, the agent will:
- Always snapshot before interacting (correct `ref` values)
- Check console errors after every navigation
- Wait for dynamic content before asserting
- Use the right tool for the job (snapshot vs screenshot)
- Follow systematic debugging workflows for blank/crashing pages

## Contributing

Found an issue or have an improvement? Open a PR or issue.

## License

MIT
