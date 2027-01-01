---
name: reel-breakdown
description: >-
  Watch a reel frame by frame and read its words, then break down the hook (first 3 seconds), structure, pacing in cuts per 10 seconds, on-screen text, payoff and CTA, with what to steal and what not to. For your own reels it gets the video through the Otto MCP (or from the user) and pairs the breakdown with real skip rate and watch time. Use when someone says "break down this reel", "analyze this video", "why does this reel work", "study this creator's reel", "map out how this video is built", or "watch my reel and tell me what happens".
license: MIT
---

# Reel breakdown

Turns a reel into a timeline you can learn from: what is on screen and what is said at each moment, where the cuts fall, and how the first three seconds earn the rest. For your own reels it lines that timeline up with Instagram's numbers, so "the hook felt slow" becomes "skip rate 41% against your usual 30%, and the first cut lands at 2.5 s".

It uses the video, transcript or screenshots that the user shares in the conversation, together with available statistics. It never reposts anything.

## 0. Initial context
Follow the shared Otto Webmaster rules ("How every skill talks to the user"). In short: use existing brand preferences from the conversation or the assistant's memory for workspace, accounts and output mode; ask only what's missing, as one multiple-choice question, and use the answers for this conversation.

Then:
- If the workspace has more than one Instagram account (`meta_page_list`), ask which one.
- Ask which reel: your own (caption, date or link) or someone else's. **Someone else's reel comes only from the user**: a file they supply, or a link plus the file or screenshots they took. This skill never fetches other people's videos.
- **Pick the path for this environment:**

| Material | Frames | Words |
|---|---|---|
| Video shared by the user | still images, if the conversation environment can view the video | the caption, a transcript the user shares, or on-screen text |
| Screenshots shared by the user | 5-8 screenshots at 0, 0.5, 1, 2, 3 s and then every few seconds | the caption and script shared by the user |

## 1. Get the video and the numbers

**Your own reel (Otto)**
1. `meta_ig_list_media` (rowLimit 60). Find the reel. Its mediaUrl identifies the video, but it can be null even for a reel that plays. Ask the user to share the video or screenshots in the conversation.
2. `meta_ig_media_insights([id], metrics: views, reach, likes, comments, shares, saved, ig_reels_avg_watch_time, reels_skip_rate)`. Watch time is **milliseconds**; skip rate is already a **percent**. Request `ig_reels_avg_watch_time` and `reels_skip_rate` only for `mediaType: VIDEO` ids (one image in the batch fails the whole call).
3. Baseline ("your usual"): use the one shared definition (see the shared Otto Webmaster rules): the median of your reels at least 3 days old from the **previous 28 days**. Take it from the brand card, settings or last weekly review if they state it; otherwise compute it from this pull and say how many days it covers. Never from just the last week or two. If the reel belongs to a series or period that runs well above or below that usual, show that comparison too, as a second line.

**Someone else's reel**: the user supplies the file (or screenshots) and, if they want, the link. No numbers except what's visible on the post; write those down with the date seen.

## 2. Review the shared material

The analysis below uses still images and words from the material the user shared, or from the viewing capabilities of the current conversation. If those are unavailable, ask the user for screenshots.

1. **Video:** Use only a video the user supplied. For someone else's reel, the same rule applies.
2. **Duration:** Use the length shown by Otto or the user.
3. **Hook stills:** Consider frames at 0, 0.5, 1, 2, and 3 seconds.
4. **Later stills:** Consider roughly one frame every 2.5 seconds.
5. **Cuts:** Infer cuts from changes between frames and scenes. With screenshots only, pacing is an estimate, and say so.
6. **Words:** Use a transcript the user shares; otherwise use the caption and on-screen text.

Transcripts may mishear names and numbers: correct them against the caption or the on-screen text and say so. Read the on-screen text from the images, not from memory.

## 3. Do

Build the timeline first, then judge.

**Hook, frame by frame (0-3 s).** For 0 s, 0.5 s, 1 s, 2 s, 3 s: what's in frame, the on-screen text, the spoken words, and movement. Then answer:
- Does frame 0 show something that makes sense with the sound off?
- Is there a question, tension or surprise by 1 s?
- Do the spoken line and the on-screen text say the same thing or two things?
- When does the first cut land?

**Structure.** Split the reel into beats from the cuts and the transcript: setup → tension → turn → payoff → CTA (rename to fit). Time each beat.

**Pacing.** Cuts per 10 s = cuts ÷ length × 10. Note where pacing changes and the longest shot.

**Payoff and CTA.** When does the promise from the hook get paid? Is there a CTA (comment, follow, save, link), and is it spoken, on screen, or only in the caption?

**Own reel: line it up with the numbers.**

| Signal vs your baseline | Look at |
|---|---|
| Skip rate higher | frames 0-1 s and the first spoken line |
| Avg watch low but skip fine | the beat where the avg watch time lands on the timeline |
| Shares low | was there a moment worth sending? name it or say "none" |
| Strong on all | which hook/structure choices to repeat |

Avg watch in seconds ÷ length × 100 = watch % (cap it at 100: replays can push average watch past the length). Put the avg-watch second on the timeline: that's roughly where the typical viewer was gone, an estimate, not a measured drop.

## 4. Output

**Visual (default):** build a visual breakdown from the JSON in the accompanying Reel breakdown description: the shots with a frame from each and its on-screen text, the sections (setup, tension, turn, payoff...), a `leave` marker at the average watch time and a `payoff` marker, the hook frames at 0, 0.5, 1, 2 and 3 s with pass/fail checks, structure, CTA, the key finding and one change. For your own reels add the KPIs against your usual. Show it as an artifact (claude.ai / Claude desktop), or a canvas (ChatGPT). Write the verdict last, from the numbers on the page. **Chat** (settings `output: chat`, or the user asks): use the format below instead.

```markdown
# Reel breakdown: <reel link> (<length> s, <date>)
Numbers (own reel): views <n>, skip <x>% (baseline <y>%), avg watch <s> s = <p>% (baseline <q>%), shares/1k reach <n> (baseline <m>). Other's reel: visible numbers as of <date>.

## Hook, 0-3 s
| t | On screen | Text | Said | Note |
| 0 s | | | | |
| 0.5 s | | | | |
| 1 s | | | | |
| 2 s | | | | |
| 3 s | | | | |
Hook verdict: <one sentence>

## Timeline
| Beat | From-to | What happens | Said (short) |

Pacing: <n> cuts in <len> s = <x> per 10 s. First cut at <t> s. Longest shot <t> s at <time>.
Payoff at <t> s. CTA: <type, where, when>. Avg viewer leaves around <t> s (own reel).

## Steal
- <technique, not words>
## Don't steal
- <what's specific to their voice, brand, footage or audience; anything that would read as a copy>
## One change for the next reel
<single variable>; hand to `hook-writer` or `reel-script`.
```

## Never

- Repost, re-upload or reuse someone else's footage, audio, script or on-screen text.
- Claim why a reel worked from one reel. Say "this suggests".
- Fetch videos from accounts the user doesn't own. Other people's videos come only as files or screenshots the user supplies.
- Invent numbers for someone else's reel.
