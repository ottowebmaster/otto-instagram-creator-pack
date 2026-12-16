<p align="center">
  <img src="assets/banner.png" alt="Otto Instagram creator pack: write the next post from what already wins on your own account" width="100%">
</p>

<h3 align="center">See what already wins on your Instagram, then write the next post from it.<br><sub>Free: the prompts and skills are MIT licensed, and connecting Otto costs nothing.<br>Built and tested on Claude. The prompts also work in ChatGPT with Otto connected.</sub></h3>

<p align="center">
  <a href="https://ottowebmaster.com/mcp"><img src="https://img.shields.io/badge/Connect%20Otto%20to%20Claude-1E9CF3?style=for-the-badge" alt="Connect Otto to Claude"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0b0b0b" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/skills-29-0b0b0b" alt="29 skills">
  <img src="https://img.shields.io/badge/prompts-9-0b0b0b" alt="9 prompts">
  <img src="https://img.shields.io/badge/version-0.1.9-0b0b0b" alt="version 0.1.9">
</p>

---

**TL;DR**

- **What:** 9 prompts and 29 skills that study your Instagram, then write the hook, the reel, the carousel and the caption from posts that already worked.
- **Why it's different:** The kickoff builds an account card from your own posts first. Accounts like yours are a second step, and only after you say yes.
- **What you get:** A keep, stop and test list, then a draft you can post yourself. Replies to comments stay drafts.
- **Start:** Connect Instagram, then paste the kickoff in [PROMPTS.md](PROMPTS.md).
- **Cost:** free. The prompts and skills are MIT licensed, and connecting Otto to Claude or ChatGPT costs nothing. The few steps that need Otto Pro are named under [Good to know](#good-to-know).

## See it

Ask what is working in your last 10 posts.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/result-dark.webp">
  <img src="assets/result-light.webp" alt="Demo scorecard for Priya's ceramics: a how-to reel at 23,600 views marked keep, a studio still at 3,140 marked stop, a kiln post marked test. Usual post 9,830 views.">
</picture>

The reply ends on one next step. The caption stays a draft.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/next-dark.webp">
  <img src="assets/next-light.webp" alt="Demo next step for Priya's ceramics: script a how-to reel, model the opening on her Dec 2 reel, and keep the caption as a draft">
</picture>

The business in these pictures is invented. The numbers are demo data, not a customer.

## Quick start

1. [Connect Otto](https://ottowebmaster.com/mcp). It takes about a minute.
2. Paste the first prompt. You don't need the skills installed for that.
3. Say the next thing when you want it:

1. *"study my account"*
2. *"what's working in my last 10 posts"*
3. *"script my next reel"*

## Install the skills

**Claude Code**

```
/plugin marketplace add ottowebmaster/otto-instagram-creator-pack
/plugin install otto-instagram-creator-pack@otto-instagram-creator-pack
```

**Claude.ai or the Claude desktop app:** download the skill zips from the [latest release](https://github.com/ottowebmaster/otto-instagram-creator-pack/releases/latest), then go to Settings → Capabilities → Skills → Upload, one zip per skill.

## The skills

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `instagram-kickoff` | Studies one Instagram account through the Otto MCP: pulls its recent posts and their numbers, works out the account's usual, names the posts well above and below it and what the winners share (format, caption, topic, opening line, posting time), and saves it all as an account file every other Instagram skill reads. Accounts like yours can be added after. Read-only. | *"study my Instagram"* |
| `content-scorecard` | Audit your recent posts (by default the last 30 days, or a longer range or post count you choose) on the Otto-connected platforms in scope (Instagram, Facebook, LinkedIn, YouTube), judged against your own median, to find which traits earn their keep and which are dead weight, ending in stop/keep/test lists, the next five posts, and an updated brand/winners.md. | *"audit my content"* |
| `reel-diagnosis` | Diagnose why an Instagram Reel over- or under-performed, using your own account's numbers pulled through the Otto MCP. | *"why did this reel flop"* |
| `hook-patterns` | Mine the hooks from your own posts (first caption line or first spoken line), rank them on the numbers Otto pulls from Instagram, Facebook and YouTube (skip rate, watch time, shares per 1,000 reach, views), sort them into patterns, and remix the winners into new hooks that keep the structure and change the words. Optionally takes a CSV of other hooks. | *"mine my hooks"* |
| `hook-writer` | Write 10 short-video hooks (spoken line, first frame and on-screen text for each) across different patterns, ranked against the hooks that actually worked on your account, pulled through the Otto MCP or read from brand/winners.md. | *"write me a hook"* |
| `reel-script` | Write a full short-video script beat by beat (spoken line, on-screen text for sound-off viewers, visual and timing for each beat, plus the caption handoff), sized to how long your viewers actually watch, using average watch time pulled through the Otto MCP. | *"script this reel"* |
| `carousel-designer` | Builds a 7-10 slide Instagram carousel from a single idea, designed to be saved and shared, modelled on the structure of your own best carousels (ranked by saves and shares per 1,000 reach from Otto), with slides designed in code from named style presets in your brand colours and rendered to PNG. | *"make this a carousel"* |
| `caption-writer` | Writes the caption, an optional call to action matched to the post's goal, alt text and 3-5 hashtags, learning from which of your own past captions performed (views, reach, search clicks) and using keywords from your real search data in Otto, in your own caption template if you have one. | *"write a caption"* |
| `cover-designer` | Design covers for Instagram Reels and YouTube Shorts in code, over a clean frame of your real footage, matched to your brand colours and fonts and checked for the 4:5, 3:4 and 1:1 crops, using your own reels pulled through the Otto MCP. | *"make a cover for this reel"* |
| `comment-to-lead` | Read the comments on your recent Instagram, Facebook and LinkedIn posts through the Otto MCP, sort them (keyword requests, questions, support, spam), draft public replies, send approved replies through Otto when your connection has reply tools, and write a DM flow (keyword triggers, first DM, replies once they answer) ready to load into an official Meta-approved DM tool such as ManyChat, since Otto doesn't send DMs. | *"check my comments"* |
| `weekly-social-review` | Weekly social media performance review across the platforms you choose (Instagram, Facebook, LinkedIn, YouTube), measured against your own baseline, ending in a short keep/change/test/stop plan for next week. | *"the weekly review"* |

## Also in the box

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `brand-brain` | Build and keep a plain `brand/` folder (settings, voice, audience, offer, facts, winners) that every Otto content skill reads, seeded from your real Instagram numbers, comments and website copy pulled through the Otto MCP, and updated when you wrap up a session. Works with a folder (Claude Code, Cowork, desktop) or without one (claude.ai, ChatGPT) via downloadable files and a short brand card. | *"set up my brand"* |
| `competitor-watch` | Break down 3-5 rival accounts to find the pattern behind their best posts, what they say in their ads, and the gaps you can own, then compare it all with your own numbers pulled through the Otto MCP. | *"break down this competitor"* |
| `reel-breakdown` | Watch a reel frame by frame and read its words, then break down the hook (first 3 seconds), structure, pacing in cuts per 10 seconds, on-screen text, payoff and CTA, with what to steal and what not to. For your own reels it gets the video through the Otto MCP (or from the user) and pairs the breakdown with real skip rate and watch time. | *"break down this reel"* |
| `story-sequence` | Lay out a run of 6-9 Instagram Stories, choosing where each poll, question box, quiz and link sticker goes to earn tap-through and DMs, built from your audience's own words and your recent reels pulled through the Otto MCP. | *"what should my stories be today"* |
| `viral-reel-planner` | Plan a short-form video (Instagram Reel, YouTube Short; TikTok from what you paste) backwards from the one result you want, building the hook checklist from your own winners and losers pulled through the Otto MCP (skip rate, watch time, shares, saves). | *"help me go viral"* |
| `sound-human` | Edit a script, caption or post so it sounds like the business owner wrote it, by comparing it with brand/voice.md and the owner's real captions pulled through the Otto MCP, removing machine-sounding habits and running a read-aloud test, while keeping every fact and claim exactly as it was. | *"this sounds like AI"* |
| `daily-pulse` | A quick daily check of yesterday's posts through the Otto MCP, shown as a small dashboard: which posts are taking off, which stalled, what to remix today, and anything broken. Same look as the weekly review, scaled down to one day. | *"how did yesterday's posts do"* |
| `best-time-to-post` | Work out when to post from your own history, comparing your posting times (converted to your timezone) with reach and views on the posts Otto pulls from Instagram, Facebook and YouTube, plus website visits by hour from GA4, and give an honest hypothesis to hold for 4 weeks. | *"what time do my posts do best"* |
| `audience-map` | Describe who your audience really is, as personas backed line by line by your real data through the Otto MCP (comments, Google reviews, YouTube age/gender and country, GA4 location and device, Search Console queries), where every claim cites its source and nothing is made up. | *"who is my audience"* |
| `profile-check` | Check the social profiles your content sends people to (Instagram first, then TikTok, YouTube, Facebook, LinkedIn, X; TikTok and X from screenshots) and propose the smallest changes so a visitor arriving from one post understands who you are, what you offer, and the one thing to do next. | *"check my profile"* |
| `content-pillars` | Builds 3-5 content pillars from evidence in your Otto data (Search Console queries, Business Profile searches, comments, your best posts per platform) and your offer, each with its share of output, the formats that work for it, and 10 seed ideas. | *"what topics should I stick to"* |
| `posting-plan` | Builds a 2-4 week posting plan from your content pillars, your own winning posts and your best posting times, checks what's already scheduled in Otto, includes recurring series, and after you approve hands posts to Otto scheduling (if your connection has it), to `post-queue`, or to you to post by hand. | *"plan my content"* |
| `topic-finder` | Research what to make next by combining four kinds of evidence through the Otto MCP (what people search for in Google, what gets watched on YouTube (yours through Otto; other channels from what you paste), what people complain about online, and your own breakout posts) into a ranked topic list where every topic shows its proof. | *"research my niche"* |
| `trend-radar` | Find rising topics for your business from real signals Otto can pull (Search Console queries compared across two windows, YouTube traffic and top videos, your own breakout posts, recent comments, Reddit when reachable) plus peer accounts you name, and give each trend a take / adapt / skip verdict with the reason it fits or doesn't. | *"what's trending for businesses like mine"* |
| `comment-insights` | Pull the comments from the sources you choose (Instagram, Facebook, LinkedIn, Google reviews, Reddit; only connected ones) through the Otto MCP, cluster them into questions, objections and requests in your audience's own words, and turn the clusters into content ideas and FAQ answers. | *"what are people asking in my comments"* |
| `content-engine` | One command that runs the whole content pipeline in order, from your real Otto data to a planned and approved reel that gets posted (through Otto scheduling, a posting queue or by hand, depending on your connection), with a comment-to-lead loop and a measurement date, by calling the other skills in this pack. Stops for your approval at each decision. | *"run the content engine"* |
| `post-queue` | Posts content you already made and approved at set times, for Otto connections that can publish but can't schedule. Builds a queue file, gets your approval on every item once, and sets up your assistant's scheduled tasks to publish each approved item through Otto when it's due. | *"post this at 9am tomorrow"* |
| `animated-short` | Makes a narrated 2.5D cartoon video in code, flat characters on 3D sets, with captions, transitions and sound, after an interview that locks the look. No image or video generation. Reads the account file and brand/video-style.md when they exist. | *"set up my video studio"* |



## The prompts

9 prompts. The full text is in [PROMPTS.md](PROMPTS.md). Paste the first one before the rest.

| Prompt | What you get |
| --- | --- |
| Kickoff: study my account | an account card of what already wins on your Instagram, which the other prompts read. |
| Kickoff, stage 2: accounts like mine | the same card, with what wins on accounts you named. |
| 1. What's working in my last 10 posts | a keep, stop and test list from your last 10 posts. |
| 2. Why did this reel work (or flop)? | the first thing that failed on one reel, and one fix. |
| 3. 10 hooks from my own winners | 10 hooks for one topic, each modelled on a post of yours. |
| 4. Script my next reel | a reel script timed to how long your viewers watch. |
| 5. Turn my best post into a carousel | a 7 to 10 slide carousel from your best saved post. |
| 6. Caption, hashtags and alt text | a short caption and a full one, plus hashtags and alt text. |
| 7. Reply to my comments | draft replies only. Nothing is sent. |

### More examples

The kickoff saves an account card that the other prompts read before they write (`instagram-kickoff`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/account-dark.webp">
  <img src="assets/account-light.webp" alt="Demo account card for Priya's ceramics: 28,350 followers, usual post 9,830 views, how-to reels kept">
</picture>

Prompt 5 turns your best saved post into a carousel, slide by slide (`carousel-designer`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/carousel-dark.webp">
  <img src="assets/carousel-light.webp" alt="Demo carousel for Priya's ceramics: three slides about a Saturday glaze class in coloured blocks, nothing posted">
</picture>

Demo data again: Priya's studio is invented.

## Good to know

- **Read-only by default.** A post, a reply, a schedule or an ad change is shown first and waits for a yes.
- **What needs Otto Pro:** Otto Pro can post a draft you approved, and can reply to comments for you.
- **Your numbers.** Comparisons use your own posts and your own recent weeks. A thin account is described as thin.
- **Visuals are made in code** from your photos and posts. No generated faces.

## FAQ

<details>
<summary><b>Do I need an Otto account?</b></summary>

Yes. The kickoff reads your Instagram through Otto. If it isn't connected, the prompt gives you the connect page instead of a guess. Connecting Otto and reading your accounts is free on every plan.
</details>

<details>
<summary><b>Will it post the reel or reply to comments?</b></summary>

No. Scripts, captions and replies come back as drafts. Otto Pro can post or reply after you approve them.
</details>

<details>
<summary><b>I have two Instagram accounts.</b></summary>

The prompt asks which one before any numbers, then stays with that one.
</details>

<details>
<summary><b>What if I don't have 30 posts yet?</b></summary>

It says the account is too thin to call a usual post, and it doesn't invent a benchmark from other creators.
</details>

<details>
<summary><b>What can Otto see on my Instagram?</b></summary>

Only the account you connected and picked. It reads your posts with their views, watch time, saves and comments, where Instagram returns them, and compares views, not reach. What a kickoff learns is saved in a `brand/` folder in your own working folder, or, in claude.ai and ChatGPT, given to you as a card to paste back.
</details>

<details>
<summary><b>Does it work with a personal Instagram account?</b></summary>

No. Otto reads Instagram through a Business or Creator account linked to a Facebook Page. The [Start Here pack's FAQ](https://github.com/ottowebmaster/otto-start-here-pack#faq) has the three-step fix.
</details>

<details>
<summary><b>How is this different from asking ChatGPT for captions?</b></summary>

A plain chat writes from nothing. These prompts first read your own posts through Otto, find the ones that beat your usual post, and model the hook, script or caption on them, naming the post each one comes from.
</details>

<details>
<summary><b>Can it study other accounts in my niche?</b></summary>

Only in stage 2 of the kickoff, after you say yes. Otto can't read another account's posts, so you paste or screenshot their recent posts, or it looks at their ads. Only public numbers are used, and no caption is copied.
</details>

<details>
<summary><b>Is the Instagram creator pack free?</b></summary>

Yes. The prompts and skills are free and MIT licensed, and connecting Otto and reading your accounts is free on every plan. Posting, scheduling, comment auto-replies, the Otto app, and changing an ad, a budget or an audience through Otto are Otto Pro.
</details>

<details>
<summary><b>Is there a limit on Otto's free plan?</b></summary>

Yes. Without a paid Otto plan, Otto answers up to 25 data reads per workspace in any 24 hours. Checking what's connected doesn't count, and one prompt can use several reads. When they're used up, Otto says so, and reads come back as the 24 hours pass. Paid Otto plans raise or remove the limit.
</details>

<details>
<summary><b>Which Claude plan do I need?</b></summary>

Any plan, including Free. Claude lets Free, Pro, Max, Team and Enterprise accounts upload skills and add a custom connector such as Otto. Skills need code execution switched on in Claude's settings. The Free plan allows one custom connector, and Otto can be that one. On Team and Enterprise, an owner adds the connector for the organization first.
</details>

<details>
<summary><b>Does it work in ChatGPT, and do I need Claude Code?</b></summary>

The prompts work in Claude or ChatGPT with Otto connected, with nothing to install. The skills are for Claude, and you don't need Claude Code: in claude.ai or the desktop app, download the skill zips from the latest release and upload each one in Settings, Capabilities, Skills. In Claude Code, the two install commands above add the whole pack.
</details>

## License

MIT. Made by [Otto Webmaster](https://ottowebmaster.com). More packs and skills: every public Otto repo is at [github.com/ottowebmaster](https://github.com/ottowebmaster).
