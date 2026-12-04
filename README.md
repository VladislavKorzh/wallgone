# Wallgone for Claude Code

[Wallgone](https://wallgone.com) makes links to web pages in other languages that open translated for the reader: the page itself, with its layout and photos, and a bar on top.

This plugin gives Claude Code:

- **The Wallgone MCP server** (`https://wallgone.com/mcp`) with the tools `make_links`, `list_links`, `get_account` and `load_ahead`. You sign in to your Wallgone account in the browser, no key needed.
- **The Wallgone skill**, which tells Claude when a Wallgone link helps and how to make one, with the MCP tools or with the API and a key in `WALLGONE_API_KEY`.

The MCP server and the API need a Starter, Pro or Premium plan.

## Install

In Claude Code:

```
/plugin marketplace add VladislavKorzh/wallgone
/plugin install wallgone@wallgone
```

Then run `/mcp`, choose `plugin:wallgone:wallgone` and sign in.

To add only the skill, without the plugin:

```bash
mkdir -p ~/.claude/skills/wallgone && curl -fsSL https://wallgone.com/skills/wallgone/SKILL.md \
  -o ~/.claude/skills/wallgone/SKILL.md
```

## What goes where

- The plugin talks only to Wallgone: the MCP server at `https://wallgone.com/mcp`, and, when the skill uses an API key from `WALLGONE_API_KEY` in place of the MCP server, the API at `https://wallgone.com/v1`.
- It sends the addresses of the pages to make links for, the reader language and, on Pro and Premium, a country. It reads back the links, the account's name, plan and usage.
- Wallgone keeps the links in your account while the account is open. A closed account's personal data is erased after 60 days. See the [Privacy Policy](https://wallgone.com/privacy).

## More

- Docs for AI assistants: https://wallgone.com/docs/ai
- API: https://wallgone.com/docs/
- Support: support@wallgone.com
