# Otto Webmaster for Claude

This repository holds four Claude plugin packs for [Otto Webmaster](https://ottowebmaster.com). Together they include **38** content skills and the same remote MCP connector (`https://otto.islaintel.com/api/mcp`, OAuth in the browser).

[Connect an agent](https://ottowebmaster.com/mcp) · [Privacy](https://ottowebmaster.com/legal/privacy-policy) · [Terms](https://ottowebmaster.com/legal/terms)

## Plugin packs (directory submission)

| Plugin id | Folder | Skills | Focus |
|-----------|--------|--------|--------|
| `otto-webmaster-social` | `plugins/otto-webmaster-social` | 14 | Create and plan social: brand brain, captions, carousels, reels, LinkedIn, posting plan |
| `otto-webmaster-analytics` | `plugins/otto-webmaster-analytics` | 12 | Reviews and diagnostics: weekly/daily pulse, hooks, comments, reel breakdown |
| `otto-webmaster-research` | `plugins/otto-webmaster-research` | 8 | Research: audience, topics, search, competitors, content-engine |
| `otto-webmaster-campaigns` | `plugins/otto-webmaster-campaigns` | 4 | Campaigns: briefs, retros, collabs, UTM builder |

Each pack includes `.claude-plugin/plugin.json`, bundled MCP connector config, `icon.png`, `LICENSE`, `README.md` (including brand notice), one shared `otto-rules.md`, and a `skills/` tree. Non-image text in each pack is kept under the directory **500 KiB** limit (with margin).

Submit each pack separately to the Claude plugin directory using repository `ottowebmaster/claude-plugin` and the **Plugin path** from the table (for example `plugins/otto-webmaster-social`).

## Authentication

OAuth in the browser. No API keys or tokens are stored in this repository. After sign-in, pick your workspace; admins may need to approve the connection in Otto Webmaster.

Each pack README includes the same **What Otto can change** disclosure as the Otto Webmaster MCP connector listing (`docs/what-otto-can-change.md`, kept in sync with `IslaIntel/webby` `lib/mcp/whatOttoCanChange.ts`).

## Hub

Sibling repos: [ottowebmaster/otto](https://github.com/ottowebmaster/otto) (connector hub), [ottowebmaster/cursor-plugin](https://github.com/ottowebmaster/cursor-plugin) (Cursor), [ottowebmaster/otto-content-skills](https://github.com/ottowebmaster/otto-content-skills) (skills source).

## License

[MIT](LICENSE) for skill instructions. Otto Webmaster name, logo, and mascot are not covered by that license; each pack README **Brand** section has the details. Repo-level [NOTICE](NOTICE) applies to this marketplace repository as a whole.