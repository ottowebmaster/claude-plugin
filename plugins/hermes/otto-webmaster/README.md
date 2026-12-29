# Otto Webmaster for Hermes

Otto Webmaster connects Hermes to the hosted Otto Webmaster service and bundles 38 content skills: Social (14), Analytics (12), Research (8), and Campaigns (4). Skills are available as `otto-webmaster:<skill>`, for example `otto-webmaster:caption-writer`, through `skills_list` and `skill_view`. Shared rules are in `otto-rules.md`.

## Install and sign in

After the catalog entry is merged:

```bash
hermes plugins install otto-webmaster
hermes plugins enable otto-webmaster
```

You need an Otto Webmaster account. The available tools depend on your Otto role and plan, and a workspace admin may need to approve the connection.

Merge the following into `~/.hermes/config.yaml` (or the active profile's config), preserving any existing `mcp_servers`, then sign in:

```yaml
mcp_servers:
  otto-webmaster:
    url: "https://otto.islaintel.com/api/mcp"
    auth: oauth
```

```bash
hermes mcp login otto-webmaster
```

Complete the browser sign-in, choose your workspace, and restart Hermes or run `/reload mcp`. Check the connection with `hermes mcp test otto-webmaster`.

## Publishing and approvals

Some changes are sent to Otto Webmaster for approval. Others, such as publishing a post, replying to a comment, or updating a campaign, take effect as soon as the tool runs. Your Otto role and plan control which actions are available.

This package uses Hermes's default approval behavior and does not disable or bypass Hermes approvals. To have Hermes ask before tool calls to this server, add `trust: untrusted` under the same `mcp_servers.otto-webmaster` entry.

## Disclosures

- **Network:** Every Otto tool call goes to the hosted endpoint `https://otto.islaintel.com/api/mcp`. Tool arguments, brand information, and files you choose to upload are sent to Otto Webmaster. Tool results, including workspace, analytics, and social content, enter the conversation and reach the model provider you use with Hermes. Skills may use public links returned by Otto to read media metadata. Standalone skills still need the Otto connector for most of their work.
- **Writes:** Depending on your permissions, tools can publish and schedule posts, reply to comments, upload media, and change campaigns or website settings. Schedules continue on Otto Webmaster's servers.
- **Local data:** Skills can read and write brand preferences in `brand/`, analytics in `social-data/`, and reports in `reports/` in the working directory. They can also ask Hermes to remember preferences, use files you provide, and generate visuals in code, which may use a local headless browser to export them.
- **Credentials:** Hermes performs the OAuth sign-in and stores its tokens in the active profile's `mcp-tokens/` directory. This package contains no credentials and does not read credential stores.
- **Local execution:** The package contains only JSON configuration and Markdown instructions. It adds no Python code, dependencies, install scripts, background processes, telemetry, or self-updater.
- **Hosted tools:** The pinned commit covers this package. The hosted service and its tool list can change independently.

## Support and legal

- [Documentation](https://ottowebmaster.com/mcp)
- Support: [Otto Webmaster](https://ottowebmaster.com) · otto@islaintel.com
- [Privacy policy](https://ottowebmaster.com/legal/privacy-policy)
- [Terms of service](https://ottowebmaster.com/legal/terms)

## Brand

Copyright (c) 2026 IslaIntel LLC (Otto Webmaster). The skills are MIT licensed (see LICENSE). The Otto name, logo and mascot are Otto's brand and are not covered by that license. They may not be reused, except to keep the small "Made with Otto Content Skills" mark that report layouts in these skills may include.
