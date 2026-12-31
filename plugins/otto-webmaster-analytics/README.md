# Otto Webmaster Analytics

Claude plugin pack for **Otto Webmaster Analytics** (repository `ottowebmaster/claude-plugin`, path `plugins/otto-webmaster-analytics`).

**Plugin id:** otto-webmaster-analytics

## Authentication

OAuth in the browser via the bundled Otto Webmaster connector (`https://otto.islaintel.com/api/mcp`).

## What Otto can change

This pack uses the **Otto Webmaster** MCP server. Many tools only **read** analytics, search, or account data. The list below is what can **send, publish, delete, spend, or change access** on a service you connected. Your Otto **plan, role, and grants** decide which write tools work; blocked calls return an error.

Skills here are written to show you the exact content and wait for your **explicit yes in chat** before calling a write tool. That is separate from server-side checks below.

### Publishing and posting

Can publish or change live content on connected **Instagram, Facebook Pages, LinkedIn** (profile or Company Page), **Google Business Profile** local posts, **WordPress** posts and pages, and **YouTube** when those connections exist. Includes Otto drafts (`otto_post_draft_save`, `otto_post_draft_publish`) and blog-plan tools when enabled.

- **Requires a `confirm` argument on the tool call** (plus reviewer/admin where stated): most Instagram publishes (`meta_ig_publish_*`), Facebook photo/Reel publishes (`meta_page_publish_photo`, `meta_page_publish_video`), and many deletes.
- **No `confirm` parameter; live when the tool succeeds** (reviewer/admin still required on Otto): examples include `meta_page_create_post`, `meta_page_update_post`, `meta_ig_reply_comment`, `meta_page_reply_comment`, `linkedin_profile_create_post`, and `linkedin_page_create_post` when your plan includes them.
- **Scheduling:** `channel_submit_plan` proposes a schedule; posts usually go out only after you approve in **Otto Webmaster** (`approveUrl`), unless your workspace auto-approves. `otto_schedule_cancel` and `otto_schedule_move` change scheduled items through Otto’s approval flow.

### Messages and comments

Can post **public comment replies** on Instagram, Facebook, LinkedIn, and YouTube, send **private replies** (DM) on supported Meta surfaces, and reply to **Google Business Profile** reviews. **Comment automation** can enable rules that reply without per-comment approval (`comment_automation_set_rule_status`) or send a prepared reply (`comment_automation_approve_reply`). Reply tools without `confirm` go live immediately when called.

### Deleting and hiding content

Can **delete** posts, media, or comments on connected social accounts, **trash** WordPress posts and pages, **delete** GBP local posts or review replies, **remove** ad entities, and **hide** comments. Permanent deletes usually require a **`confirm` argument** on the call.

### Advertising and spend

Can **create, update, pause, or remove** campaigns, ad sets, and ads on connected **Meta, Google Ads, LinkedIn Ads, X Ads, and ChatGPT Ads** accounts. Turning campaigns **on** or raising budgets can **spend money**. Many ad writes require a **`confirm` argument** and reviewer or admin access.

### Payments and billing

This connector has **no tools that charge your card or change Otto subscription billing**. Spend happens on **connected ad platforms** (and **Shopify** catalog/inventory tools if you connect Shopify).

### Access and connections

`otto_connect_link` returns a browser link to **connect or reconnect** Google, Meta, YouTube, Shopify, and other integrations. **Workspace admins** approve connections in Otto Webmaster. MCP does **not** invite workspace members or change org permissions.

### Data Otto stores

Otto stores **workspace settings, schedules, drafts, media library files, automation rules, and audit logs** needed to run the product. **Form webhook** tools forward submissions to destinations you configure and do **not** store submission body content in Otto.

**This pack:** analytics skills are read-only on platforms by default; `comment-to-lead` may call reply tools only after you approve each reply. The connector still exposes the write tools above if your plan allows them.

## Skills in this pack

- daily-pulse
- weekly-social-review
- content-scorecard
- reel-diagnosis
- reel-breakdown
- hook-patterns
- hook-test
- best-time-to-post
- comment-insights
- comment-to-lead
- profile-check
- social-proof-finder

Shared Otto rules: otto-rules.md at the plugin root.

## Support and legal

- [Otto Webmaster](https://ottowebmaster.com)
- [Privacy policy](https://ottowebmaster.com/legal/privacy-policy)
- [Terms of service](https://ottowebmaster.com/legal/terms)

Account questions: otto@islaintel.com

## Brand

Copyright (c) 2026 IslaIntel LLC (Otto Webmaster). The skills are MIT licensed (see LICENSE). The Otto name, logo and mascot are Otto's brand and are not covered by that license. They may not be reused, except to keep the small "Made with Otto Content Skills" mark that report layouts in these skills may include.