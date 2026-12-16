# Instagram creator pack: prompt pack

Use these with Otto connected in Claude or ChatGPT.

**How to use it**

1. Open Claude (or ChatGPT) with Otto connected. Not connected yet? Go to ottowebmaster.com/mcp and connect it first; it takes about a minute.
2. Paste the kickoff first. It learns your account. The other prompts build on that card.
3. Each prompt pulls your numbers through Otto. There is nothing to export.

For people who connected Instagram. Stage 1 is your own account. Stage 2, accounts like yours, waits until you say yes.

## Kickoff: study my account
*What you get: an account card of what already wins on your Instagram, which the other prompts read.* Skill: `instagram-kickoff`

```
Use the instagram-kickoff skill. If more than one Instagram account is connected, ask which one before any numbers. Using Otto, pull my posts from the previous 28 days. If the first page is still inside that window, keep pulling until the window is covered. My usual is the median views of posts at least 3 days old in that window. Use views, not reach. Name posts at 2x that usual or more, and the weakest. If those posts fall in one short burst, say so and don't treat the hour or weekday as a habit. Say what the winners share: format, opening line, length, topic, caption, time of day. Give me an Instagram account card I can paste back: niche, what wins, my best and worst with the numbers and dates, voice, formats to copy, formats to stop. If a number isn't available, say so and carry on. Do not look at other accounts yet. Next step: ask if I want accounts like mine added.
```

## Kickoff, stage 2: accounts like mine
*What you get: the same card, with what wins on accounts you named.* Skill: `instagram-kickoff`

```
Use the instagram-kickoff skill. Add accounts like mine to the Instagram account card you already made. Suggest a few from my own topics, then use the 5 to 10 I confirm. For each, use what Otto can see of their public posts. If it can't, ask me to paste the last 12 posts with the visible numbers, or a screenshot. Score their posts against their own median views. Add what those winners share, and say you only have public views. Never copy a caption. If a number isn't available, say so and carry on. End with one next step.
```

## 1. What's working in my last 10 posts
*What you get: a keep, stop and test list from your last 10 posts.* Skill: `content-scorecard`

```
Use the content-scorecard skill. If more than one Instagram account is connected, ask which one before any numbers. Using Otto, compare my last 10 posts with my usual: the median views of posts at least 3 days old from the previous 28 days. If the first page of posts is still inside that window, keep pulling until it is covered. Views, not reach. If those posts fall in one short burst, say so and skip the time. Which traits show up in the winners and not the weaker posts (format, opening line, length, topic, time)? Give me a keep, stop and test list, each with one line of evidence. If a number isn't available, say so and carry on. End with one next step.
```

## 2. Why did this reel work (or flop)?
*What you get: the first thing that failed on one reel, and one fix.* Skill: `reel-diagnosis`

```
Use the reel-diagnosis skill. If more than one Instagram account is connected, ask which one before any numbers. Diagnose my most recent reel [or: the reel about ___] with Otto. Check in order: the hook, the watch time against the length, then saves and shares. If the reel's length isn't available, compare watch time with my other reels and say the length is missing. Stop at the first thing that is weaker than my own usual (median of my other reels from the previous 28 days). Give me one fix for the next reel. If a number isn't available, say so and carry on. End with one next step.
```

## 3. 10 hooks from my own winners
*What you get: 10 hooks for one topic, each modelled on a post of yours.* Skill: `hook-writer`

```
Use the hook-writer skill. If more than one Instagram account is connected, ask which one before any numbers. Pull my Instagram posts through Otto and rank the opening lines by views against my usual (median views, previous 28 days, posts at least 3 days old). Write 10 hooks for a post about [topic], each using a pattern from my own winners, plus the on-screen text for the first frame. Say which past post each one is modelled on. Don't copy a line. If a number isn't available, say so and carry on. End with one next step: pick one and say "script this".
```

## 4. Script my next reel
*What you get: a reel script timed to how long your viewers watch.* Skill: `reel-script`

```
Use the reel-script skill. Write a reel script about [topic]. If more than one Instagram account is connected, ask which one first. Size it to how long my viewers watch: check my average watch time in Otto and say the number you used. Beat by beat: what I say, the on-screen text, what's on screen, and the seconds. Use my account card if I pasted one. End with the caption. If watch time isn't available, say so, use 20 seconds, and say that's a stand-in. End with one next step.
```

## 5. Turn my best post into a carousel
*What you get: a 7 to 10 slide carousel from your best saved post.* Skill: `carousel-designer`

```
Use the carousel-designer skill. If more than one Instagram account is connected, ask which one before any numbers. Using Otto, find my best post of the last 60 days by saves. If the first page is still inside that window, keep pulling until it is covered. If saves aren't available, use views and say so. Turn that idea into a 7 to 10 slide carousel meant to be saved: the text of each slide, a strong first slide, and a last slide with one action. If you can make files, design the slides in code. Give me the caption. Don't post it. End with one next step.
```

## 6. Caption, hashtags and alt text
*What you get: a short caption and a full one, plus hashtags and alt text.* Skill: `caption-writer`

```
Use the caption-writer skill. Write the caption for this post: [describe it or paste a draft]. If more than one Instagram account is connected, ask which one first. Check my best captions through Otto and follow what they share. One call to action, 3 to 5 hashtags, and alt text. Two lengths: short and full. Stay in my voice. If I have no past captions, say so and write from the draft alone. Don't post it. End with one next step.
```

## 7. Reply to my comments
*What you get: draft replies only. Nothing is sent.* Skill: `comment-to-lead`

```
Use the comment-to-lead skill. If more than one Instagram account is connected, ask which one before any numbers. Read the comments on my last 10 Instagram posts through Otto. Sort them into questions, buying signals, praise and spam. Draft a short reply for each question and buying signal, in my voice. Drafts only: do not send anything. If there are no comments, say so and stop. If comments aren't available, say so and stop. Next step: ask which drafts I want to keep.
```

**Next step to show at the end of the page:** Otto Pro can post a draft you approved, and can reply to comments for you. Until then, you copy the draft and post it yourself.
