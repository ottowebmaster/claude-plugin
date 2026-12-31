# Otto Webmaster Analytics

Claude plugin pack for **Otto Webmaster Analytics** (repository `ottowebmaster/claude-plugin`, path `plugins/otto-webmaster-analytics`).

**Plugin id:** otto-webmaster-analytics

## Authentication

OAuth in the browser via the bundled Otto Webmaster connector (`https://otto.islaintel.com/api/mcp`).

## What Otto can change

Otto Webmaster MCP tools read connected marketing accounts and can change live data when the signed-in person is allowed. These tools do **not** charge your Otto Webmaster subscription, open checkout, or change payment methods on ottowebmaster.com. They can still spend or commit money on **connected** ad accounts, Shopify, or similar services when a write tool activates delivery.

**Roles:** Most customer-visible writes need org **reviewer** or **admin**. Blog volume and calendar tools need **admin**. OAuth connectors and bearer tokens are approved or created by an org **admin** only.

**Tiers (workspace subscription):** On Otto Starter, tools can read data and publish organic social posts (Facebook, Instagram, LinkedIn organic, GBP local posts, saved post drafts). Other mutating tools return an upgrade notice. Comment and review replies from chat, ad edits, `channel_submit_plan`, scheduling moves, and AI image generation need higher tiers (Pro/Enterprise/Agency depending on the action). GBP review replies are **not** behind the Ads/Socials write lock—only read-and-post-only workspaces are refused from chat.

### Publishing and posting

- **Facebook Pages and Instagram (organic):** Text/link posts and post message edits on Facebook publish immediately when the tool succeeds (`meta_page_create_post`, `meta_page_update_post`) with no `confirm` parameter. Photo, video, carousel, and Reel publishes require `confirm` on the tool call after the owner agrees (`meta_page_publish_photo`, `meta_page_publish_video`, `meta_ig_publish_image`, `meta_ig_publish_carousel`, `meta_ig_publish_reel`). `otto_post_draft_publish` posts a saved draft immediately and also requires `confirm` after the owner has seen the draft.
- **LinkedIn (organic):** Company Page and personal profile posts publish immediately (`linkedin_page_create_post`, `linkedin_profile_create_post`); no `confirm` parameter.
- **Google Business Profile:** New and updated local posts go live immediately (`gbp_create_local_post`, `gbp_update_local_post`); no `confirm` parameter. Deletes need `confirm` (`gbp_delete_local_post`).
- **WordPress:** Creates and updates to posts, pages, media, categories, tags, and comments can change the customer site (`wordpress_*` write tools). `wordpress_trash_post` and `wordpress_trash_page` move content to trash immediately with no `confirm` parameter; optional `force` permanently deletes (admin).
- **Blog:** Admin tools change articles-per-day, request replanning or drafting, edit unpublished articles, and record approve/skip decisions (`otto_blog_*`). Publishing finished articles runs through Otto's blog jobs, not an instant MCP publish button.
- **Structured multi-step changes:** `channel_submit_plan` stores a pending bundle (social posts, ads, SEO/site ops) for **approval in Otto Webmaster**; it does not call Meta, Google, or LinkedIn during the submit. After approval, Otto executes the steps. Optional `publishAt` schedules after approval; some external connectors may auto-approve qualifying organic social schedules per workspace settings. `otto_schedule_cancel` and `otto_schedule_move` only open a **confirm card** in Otto Webmaster—nothing cancels or moves until a person confirms there.

### Sending messages and public replies

- **Public comment replies:** Facebook, Instagram, and LinkedIn Page comment replies post immediately (`meta_page_reply_comment`, `meta_ig_reply_comment`, `linkedin_page_reply_comment`); no `confirm` parameter. They may be refused from chat on read-and-post-only workspaces; Facebook, Instagram, and LinkedIn Page replies also need expanded entitlements when social/ads writes are locked from chat.
- **Comment hide/show:** Facebook and Instagram hide or unhide comments immediately (`meta_page_set_comment_hidden`, `meta_ig_set_comment_hidden`); no `confirm` parameter, with the same chat entitlement rules as public comment replies on those networks.
- **Google Business Profile review replies:** Owner replies publish immediately (`gbp_reply_review`); no `confirm` parameter. Only read-and-post-only workspaces are refused from chat (GBP is not in the Ads/Socials write lock).
- **Private Meta DMs:** One private reply per comment requires `confirm` (`meta_page_private_reply_comment`, `meta_ig_private_reply_comment`). `comment_automation_approve_reply` sends drafted public and/or private replies and requires `confirm`.
- **Website forms:** `otto_forms_create_hook` creates a public form URL. Submissions forward to a Google Sheet or send a configured **email to the person who submitted** (`gmail_warmup` destination). Otto does not return submission bodies to the chat. `otto_forms_test_submit` sends a marked test row (not for email destinations).
- There are **no** MCP tools to send arbitrary email campaigns or SMS.

### Deleting content

Many deletes require `confirm` when the schema includes it: Facebook/Instagram posts and comments, LinkedIn post deletes, GBP local posts and review-reply deletes, Search Console sitemap deletes, ad entity removals, and similar. WordPress trash tools do **not** use `confirm` (see Publishing). Setting a Shopify product to `ACTIVE` via `shopify_update_product` requires `confirm` but is not a delete. Some Instagram post deletes may be refused by Instagram's API even with `confirm`.

### Ad spend and campaign changes

Write tools exist for **Meta Ads**, **Google Ads**, **LinkedIn Ads**, **X Ads**, and **ChatGPT Ads**: campaigns, ad sets/ad groups, ads, creatives, budgets, bids, and status. New entities usually default to **paused/draft**; turning on delivery or changing budgets typically requires `confirm` and reviewer/admin access. Read tools report spend and performance only.

### Payments and billing

**No** MCP tool runs Otto Webmaster checkout, changes your Otto invoice, or stores payment cards. Inactive workspaces may receive payment-required errors on some tools. Ad and commerce tools can affect spend on external platforms once activated.

### Access and connections

- `otto_connect_link` returns a URL for the user to sign in and **connect** Google, Meta, LinkedIn, Shopify, and other sources. MCP does **not** disconnect integrations; revocation is in Otto Webmaster settings.
- **OAuth:** Connecting Claude, ChatGPT, Cursor, or similar requires org admin approval on Otto's consent screen.
- **Comment automation:** Creating or updating rules is draft-only until `comment_automation_set_rule_status` **enables** a rule with `confirm` (admin); an enabled rule can reply without per-reply approval.

### YouTube

No `youtube_*` tools are available on Otto's hosted MCP gateway (`/api/mcp`), including analytics reads and reporting. YouTube remains in the Otto Webmaster web app with its own approvals.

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