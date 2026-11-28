# Otto for Claude

Claude plugin for the hosted Otto connector and the 38 content skills. The marketplace name is `otto`. The skills-only pack stays [ottowebmaster/otto-content-skills](https://github.com/ottowebmaster/otto-content-skills).

[Otto](https://ottowebmaster.com) · [Connect an agent](https://ottowebmaster.com/mcp) · [Claude setup](https://ottowebmaster.com/introduction/mcp/claude) · [ChatGPT setup](https://ottowebmaster.com/introduction/mcp/chatgpt) · [Cursor setup](https://ottowebmaster.com/introduction/mcp/cursor) · [Privacy](https://ottowebmaster.com/legal/privacy-policy) · [Terms](https://ottowebmaster.com/legal/terms)

Claude Code:

```
/plugin marketplace add ottowebmaster/claude-plugin
/plugin install otto@otto
```

The directory connector (the MCP server) and the plugin bundle are two submissions. Both are listed in [SUBMISSIONS.md](https://github.com/ottowebmaster/otto/blob/main/SUBMISSIONS.md).

MCP URL: `https://otto.islaintel.com/api/mcp`

## Skills

| Skill | What it does |
|---|---|
| `audience-map` | Describe who your audience really is, as personas backed line by line by your real data through the Otto MCP (comments, Google reviews, YouTube age/gender and country, GA4 location and device, Search Console queries), where every claim cites its source and nothing is made up |
| `best-time-to-post` | Work out when to post from your own history, comparing your posting times (converted to your timezone) with reach and views on the posts Otto pulls from Instagram, Facebook and YouTube, plus website visits by hour from GA4, and give an honest hypothesis to hold for 4 weeks |
| `brand-brain` | Build and keep a plain `brand/` folder (settings, voice, audience, offer, facts, winners) that every Otto content skill reads, seeded from your real Instagram numbers, comments and website copy pulled through the Otto MCP, and updated when you wrap up a session |
| `campaign-plan` | Write a one-page, decision-ready campaign brief (goal, audience, offer, message, channels, organic plan, paid plan, measurement) with targets set from your own numbers pulled through the Otto MCP: organic medians on Instagram, Facebook and LinkedIn, GA4 conversions, and Meta ads history (CPM, CTR, CPC, cost per result) if connected |
| `campaign-retro` | Look back at a finished campaign or launch using everything Otto can pull for its date window (posts and their numbers on Instagram, Facebook, LinkedIn and YouTube; GA4 sessions, landing pages and UTM campaigns; Meta ads insights when this connection can read them) and decide what to repeat, change and stop |
| `caption-writer` | Writes the caption, an optional call to action matched to the post's goal, alt text and 3-5 hashtags, learning from which of your own past captions performed (views, reach, search clicks) and using keywords from your real search data in Otto, in your own caption template if you have one |
| `carousel-designer` | Builds a 7-10 slide Instagram carousel from a single idea, designed to be saved and shared, modelled on the structure of your own best carousels (ranked by saves and shares per 1,000 reach from Otto), with slides designed in code from named style presets in your brand colours and rendered to PNG |
| `comment-insights` | Pull the comments from the sources you choose (Instagram, Facebook, LinkedIn, Google reviews, Reddit; only connected ones) through the Otto MCP, cluster them into questions, objections and requests in your audience's own words, and turn the clusters into content ideas and FAQ answers |
| `comment-to-lead` | Read the comments on your recent Instagram, Facebook and LinkedIn posts through the Otto MCP, sort them (keyword requests, questions, support, spam), draft public replies, send approved replies through Otto when your connection has reply tools, and write a DM flow (keyword triggers, first DM, replies once they answer) ready to load into an official Meta-approved DM tool such as ManyChat, since Otto doesn't send DMs |
| `competitor-watch` | Break down 3-5 rival accounts to find the pattern behind their best posts, what they say in their ads, and the gaps you can own, then compare it all with your own numbers pulled through the Otto MCP |
| `content-engine` | One command that runs the whole content pipeline in order, from your real Otto data to a planned and approved reel that gets posted (through Otto scheduling, a posting queue or by hand, depending on your connection), with a comment-to-lead loop and a measurement date, by calling the other skills in this pack |
| `content-pillars` | Builds 3-5 content pillars from evidence in your Otto data (Search Console queries, Business Profile searches, comments, your best posts per platform) and your offer, each with its share of output, the formats that work for it, and 10 seed ideas |
| `content-scorecard` | Audit your recent posts (by default the last 30 days, or a longer range or post count you choose) on the Otto-connected platforms in scope (Instagram, Facebook, LinkedIn, YouTube), judged against your own median, to find which traits earn their keep and which are dead weight, ending in stop/keep/test lists, the next five posts, and an updated brand/winners.md |
| `cover-designer` | Design covers for Instagram Reels and YouTube Shorts in code, over a clean frame of your real footage, matched to your brand colours and fonts and checked for the 4:5, 3:4 and 1:1 crops, using your own reels pulled through the Otto MCP |
| `creator-collab` | Plan a creator, influencer or UGC collaboration end to end, as drafts only (you send every message yourself): decide if a creator fits using evidence from what they post, write the first message, write the brief they film from, cover usage rights and disclosure, and measure the result with your own Otto data (UTM links, GA4, Instagram insights on the collab post) |
| `daily-pulse` | A quick daily check of yesterday's posts through the Otto MCP, shown as a small dashboard: which posts are taking off, which stalled, what to remix today, and anything broken |
| `hook-patterns` | Mine the hooks from your own posts (first caption line or first spoken line), rank them on the numbers Otto pulls from Instagram, Facebook and YouTube (skip rate, watch time, shares per 1,000 reach, views), sort them into patterns, and remix the winners into new hooks that keep the structure and change the words |
| `hook-test` | Design a one-variable hook test (two openings, everything else held), declare the deciding metric and minimum sample before posting, then score it later from live Instagram or YouTube numbers pulled through Otto |
| `hook-writer` | Write 10 short-video hooks (spoken line, first frame and on-screen text for each) across different patterns, ranked against the hooks that actually worked on your account, pulled through the Otto MCP or read from brand/winners.md |
| `linkedin-post` | Write a founder or expert LinkedIn post from something the author actually did, saw or decided, shaped by what has worked on your own LinkedIn (pulled through the Otto MCP), with an optional post image built in code, and publish or schedule it on your personal profile or Company Page only after you approve the exact text |
| `message-check` | Check whether your website, bio and recent posts all say one clear thing, by reading your site and captions and comparing them with what people actually search to find you (Search Console via Otto), then return one positioning line, its proof, and what to stop saying |
| `post-queue` | Posts content you already made and approved at set times, for Otto connections that can publish but can't schedule |
| `posting-plan` | Builds a 2-4 week posting plan from your content pillars, your own winning posts and your best posting times, checks what's already scheduled in Otto, includes recurring series, and after you approve hands posts to Otto scheduling (if your connection has it), to `post-queue`, or to you to post by hand |
| `profile-check` | Check the social profiles your content sends people to (Instagram first, then TikTok, YouTube, Facebook, LinkedIn, X; TikTok and X from screenshots) and propose the smallest changes so a visitor arriving from one post understands who you are, what you offer, and the one thing to do next |
| `reel-breakdown` | Watch a reel frame by frame and read its words, then break down the hook (first 3 seconds), structure, pacing in cuts per 10 seconds, on-screen text, payoff and CTA, with what to steal and what not to |
| `reel-diagnosis` | Diagnose why an Instagram Reel over- or under-performed, using your own account's numbers pulled through the Otto MCP |
| `reel-script` | Write a full short-video script beat by beat (spoken line, on-screen text for sound-off viewers, visual and timing for each beat, plus the caption handoff), sized to how long your viewers actually watch, using average watch time pulled through the Otto MCP |
| `repurpose` | Takes one proven piece (your top YouTube video, a breakout reel, or a blog post that ranks, chosen from your Otto data) and turns it into reels, a carousel, a LinkedIn post, a Facebook post and a blog outline, each fitted to its platform, plus the order to release them |
| `search-and-social` | Connect what people search with what you post |
| `shot-list` | Turn a reel script into a phone-only shot list for filming real footage, in filming order, grouped by location, with framing, duration and the line each shot covers, and check your Otto media library for footage you already have |
| `social-proof-finder` | Find the proof you already have (Google reviews, positive comments on Instagram and Facebook, testimonials on your own site, DMs and emails you share) through the Otto MCP, match each piece to the claim it supports, check permission, and save a reusable proof bank |
| `sound-human` | Edit a script, caption or post so it sounds like the business owner wrote it, by comparing it with brand/voice.md and the owner's real captions pulled through the Otto MCP, removing machine-sounding habits and running a read-aloud test, while keeping every fact and claim exactly as it was |
| `story-sequence` | Lay out a run of 6-9 Instagram Stories, choosing where each poll, question box, quiz and link sticker goes to earn tap-through and DMs, built from your audience's own words and your recent reels pulled through the Otto MCP |
| `topic-finder` | Research what to make next by combining four kinds of evidence through the Otto MCP (what people search for in Google, what gets watched on YouTube (yours through Otto; other channels from what you paste), what people complain about online, and your own breakout posts) into a ranked topic list where every topic shows its proof |
| `trend-radar` | Find rising topics for your business from real signals Otto can pull (Search Console queries compared across two windows, YouTube traffic and top videos, your own breakout posts, recent comments, Reddit when reachable) plus peer accounts you name, and give each trend a take / adapt / skip verdict with the reason it fits or doesn't |
| `utm-builder` | Build tracked links for your posts and campaigns with one lowercase naming scheme, one link per platform and post, a running log file, and a check in GA4 through Otto (sessionSource / sessionCampaignName) that the tags actually arrive |
| `viral-reel-planner` | Plan a short-form video (Instagram Reel, YouTube Short; TikTok from what you paste) backwards from the one result you want, building the hook checklist from your own winners and losers pulled through the Otto MCP (skip rate, watch time, shares, saves) |
| `weekly-social-review` | Weekly social media performance review across the platforms you choose (Instagram, Facebook, LinkedIn, YouTube), measured against your own baseline, ending in a short keep/change/test/stop plan for next week |

The same 38 folders are in this repo under `skills/`. The skills-only pack, with the Claude installer, stays at [ottowebmaster/otto-content-skills](https://github.com/ottowebmaster/otto-content-skills).

## Data

This repo holds instructions and the address of Otto's MCP server. It has no tokens. When you use it, your agent sends the conversation to `https://otto.islaintel.com/api/mcp` over HTTPS, signed in as you.

The plugin is free to install. It talks to the hosted [Otto](https://ottowebmaster.com) service (Starter or Pro). Setup for each agent is on [Connect an agent](https://ottowebmaster.com/mcp).

[Privacy](https://ottowebmaster.com/legal/privacy-policy) · [Terms](https://ottowebmaster.com/legal/terms) · Support: [otto@islaintel.com](mailto:otto@islaintel.com)

Reviewers: use OAuth, sign in, pick the org, and approve as an admin. Then call a read such as `otto_health`. No password belongs in this repo. IslaIntel will provision the test org.

## License

[MIT](LICENSE) for the skills. The Otto name, logo, and mascot are not covered by that license. See [NOTICE](NOTICE).

