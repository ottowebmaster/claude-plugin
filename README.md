# Otto Webmaster for Claude

This repository is a **marketplace** of four Claude plugins for [Otto Webmaster](https://ottowebmaster.com). Together they ship all **38** content skills and the same remote MCP connector (`https://otto.islaintel.com/api/mcp`, OAuth in the browser). Install one pack or all four.

[Connect an agent](https://ottowebmaster.com/mcp) · [Claude setup](https://ottowebmaster.com/introduction/mcp/claude) · [Privacy](https://ottowebmaster.com/legal/privacy-policy) · [Terms](https://ottowebmaster.com/legal/terms)

## Plugin packs (submit each folder to the directory)

| Plugin id | Folder | Skills | Focus |
|-----------|--------|--------|--------|
| `otto-webmaster-social` | `plugins/otto-webmaster-social` | 14 | Create and publish: brand brain, captions, carousels, reels, LinkedIn, posting plan |
| `otto-webmaster-analytics` | `plugins/otto-webmaster-analytics` | 12 | Reviews and diagnostics: weekly/daily pulse, hooks, comments, reel breakdown |
| `otto-webmaster-research` | `plugins/otto-webmaster-research` | 8 | Research: audience, topics, search, competitors, content-engine |
| `otto-webmaster-campaigns` | `plugins/otto-webmaster-campaigns` | 4 | Campaigns: briefs, retros, collabs, UTM builder |

Each pack includes its own `.claude-plugin/plugin.json`, `.mcp.json`, `icon.png`, `LICENSE`, `README.md`, one shared `otto-rules.md`, and a `skills/` tree. Non-image text in each pack is kept under the directory **500 KiB** limit (with margin).

**Directory submission:** use repository `ottowebmaster/claude-plugin` and set **Plugin path** to one row in the table (for example `plugins/otto-webmaster-social`). Re-submit each pack separately.

## Install (Claude Code marketplace)

```
/plugin marketplace add ottowebmaster/claude-plugin
/plugin install otto-webmaster-social@otto-webmaster
```

Install additional packs the same way (`otto-webmaster-analytics@otto-webmaster`, etc.).

```bash
claude plugin marketplace add ottowebmaster/claude-plugin
claude plugin install otto-webmaster-social@otto-webmaster
```

## Authentication

OAuth in the browser. No API keys or tokens are stored in this repository. After sign-in, pick your workspace; admins may need to approve the connection in Otto Webmaster.

## Hub

Sibling repos: [ottowebmaster/otto](https://github.com/ottowebmaster/otto) (connector hub), [ottowebmaster/cursor-plugin](https://github.com/ottowebmaster/cursor-plugin) (Cursor). Skills-only installer: [ottowebmaster/otto-content-skills](https://github.com/ottowebmaster/otto-content-skills).

## License

[MIT](LICENSE) for skill instructions. Otto Webmaster name and logo are not covered; see [NOTICE](NOTICE).