---
name: post-queue
description: >-
  Plans when to post content you already made and approved: a visual queue with platform, time and full captions. When a slot is due, you come back in the chat, review that item, and only then publish through Otto (one explicit yes per post). Use when someone says "queue these posts", "post one a day for a week", or "when should these go out" and Otto scheduling (channel_submit_plan) is not available.
license: MIT
---

# Post queue

Some Otto connections can publish now but can't schedule for later through Otto. This skill **plans** approved posts with dates and times; it does **not** run anything in the background. Nothing goes to a platform until you are in an active conversation, you see the exact post again, and you say yes to that item. Prefer `channel_submit_plan` when your connection includes it (`posting-plan` step 5).

## 0. Setup

Follow the settings, scope and capability rules in `otto-rules.md` at the plugin root (next to the `skills/` folder) ("How every skill talks to the user"). In short:
- Read `brand/settings.md` (or the assistant's memory) for workspace, accounts and timezone. Ask only what's missing, in one bundled multiple-choice question, and save the answers only where the user already asked to keep settings (never write queue or log files to disk unless they explicitly ask to save a queue file in this chat).
- Only queue for platforms the user named, or the defaults in settings.
- **Capability check first.** If this session has `channel_submit_plan` (scheduling with `publishAt`), schedule through Otto instead (`posting-plan` step 5). This skill is for connections with publish tools (`meta_ig_publish_reel`, `meta_page_publish_video`, ...) where `channel_submit_plan` is missing or comes back refused. With neither, give the user the files, captions and times to post by hand.
- Output is visual by default (artifact / HTML file / canvas) unless settings or the user say chat.

Skill questions: posting times (e.g. 9:00, 12:00, 16:00) and the daily cap (default 3 posts a day per account).

## 1. Build the queue (in the conversation)

Show the queue as the deliverable: one card per post with platform, account, time with timezone, full caption, and previews of video/cover/images. Optionally mirror the same structure as a downloadable artifact; **do not** create `social-data/queue/queue.json`, scheduled tasks, or other files on the user's machine unless they explicitly ask to save a queue file to their project folder.

Each planned item needs:
- Platform and account (ids from settings)
- `publishAt` and `timeZone` (IANA)
- Exact approved caption (final text, not notes; Instagram max 2,200 characters)
- Media: paths or library `mediaId`s the user already approved, or instructions to upload at publish time
- Status in the visual only: `planned` → `ready to publish` (after your yes on that item) → `posted` (after a successful Otto tool in this chat) or `skipped`

Platform tools when you publish (same session, after a fresh yes): Instagram reel `meta_ig_publish_reel` (igAccountId, mediaId, caption, optional coverMediaId, `confirm: [REDACTED]`). Facebook reel `meta_page_publish_video` (pageId, mediaId, caption as `description`, optional coverMediaId, confirm [REDACTED]). Instagram image/carousel tools need public image URLs unless you upload to the Otto library in this chat with the user watching each step.

## 2. Approval in this chat

Show the whole queue. Ask once: approve all, approve some (list ids), or change something. Mark approved items in the visual. Any change to caption or media after approval needs a new yes before publish.

## 3. When a slot is due (you must be here)

When the user returns (or says "post what's due"), list only items whose time has arrived (up to 30 minutes past, in their timezone) and still are not `posted`. For each item, in order:
1. Show the full post again (caption, media, account, platform).
2. Ask: "Publish this now? (yes / skip / edit)"
3. On **yes** only: upload to the Otto library if needed (`media_create_upload` → upload → `media_complete` with the user aware), then call the platform publish tool once. On success, record the permalink in the chat and mark `posted`.
4. On skip: mark `skipped` and continue.
5. On failure: show the error, do not retry in a loop, and leave the item for the user to fix.

Never publish an item that wasn't re-approved in this turn. Never publish over the daily cap without the user agreeing.

## 4. After posts go out

Summarize in chat: posted (with links), skipped, still planned. Hand posted items to `comment-to-lead` and, from day 3, `reel-diagnosis`.

## Output

The queue as a visual: one card per item (preview, platform, time, caption, status). In chat mode, a table: id | platform | time | caption (first 60 characters) | status.

## Never

- Set up scheduled tasks, cron jobs, background agents, or any automation that calls publish tools while the user is away.
- Write queue or log files to disk unless the user explicitly asked to save them in this conversation.
- Publish without showing the exact post in this chat and getting yes for that item in this same conversation.
- Retry a failed post in a loop, or post over the daily cap.
- Use browser automation or any route other than Otto's publish tools.
- Say something is posted without a permalink from the tool result.
- Use this when `channel_submit_plan` is available and not refused.