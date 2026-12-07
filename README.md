# Ad Launch Preflight: a Claude skill

Say **"I'm about to run ads"** and Claude walks you through five checks before you spend a dollar. You get a one-page launch brief marked **GO** or **FIX FIRST**.

**[⬇️ Download ad-launch-preflight.zip](https://github.com/shannonmcgivney/ad-launch-preflight/releases/latest/download/ad-launch-preflight.zip)**

Use this link, not GitHub's green Code button, which zips the whole repo instead of just the skill.

Most wasted ad money goes out in the first week, on campaigns that launched with a fuzzy goal, broken tracking or a single ad. None of that can be fixed afterwards, because the data you'd need was never collected. This skill does that work up front.

## The five gates

| Gate | Passes when |
|---|---|
| **1. One objective, one number** | You can say it in one sentence: "Get webinar sign-ups at $25 or less each; $750 over 14 days ≈ 30 sign-ups." The target is worked back from your price and close rate. |
| **2. Measurement works and waits for consent** | Pixel and Conversions API send the same event without double-counting, a test conversion shows up once, every ad URL has UTMs, and nothing tracks the visitor before they click Accept. |
| **3. Enough creative to learn from** | 3 to 5 ads with genuinely different ideas (not just new colours), each with a one-line hypothesis. |
| **4. An audience that fits the goal** | One line on who it's for, the targeting that reaches them (on Reddit: communities, interests, keywords), and who to exclude. |
| **5. A watch-list written before launch** | The number you'll judge by, when you'll look, and rules with numbers, e.g. "an ad that spends 2× the target with no conversions gets paused." |

Gate 2 matters most. If you can't measure, you can't read the first week's spend. And in some places, tracking people before they consent can expose you to lawsuits.

The skill works for Reddit, Meta (Facebook and Instagram), LinkedIn, Google and TikTok. The brief template is in `skills/ad-launch-preflight/assets/launch-brief.md`.

## Install

**Claude.ai or the Claude desktop app:** download `ad-launch-preflight.zip` (don't unzip it), then go to **Customize → Skills → + Add → Upload skill** and pick the zip.

**Claude Code:**

```bash
git clone https://github.com/shannonmcgivney/ad-launch-preflight.git
cp -R ad-launch-preflight/skills/ad-launch-preflight ~/.claude/skills/
```

## Try it

- "I'm about to run Reddit ads for my course. $600 for two weeks. Get it ready to launch."
- "I want to boost my LinkedIn post about the workshop. What should I check first?"
- "Set up my Meta campaign for the webinar. What should I track?"

## Works well with

- [Consent Before Tracking](https://github.com/shannonmcgivney/consent-before-tracking) checks and fixes Gate 2's "nothing tracks before Accept".
- [Content Angles](https://github.com/shannonmcgivney/content-angles) writes the different ad ideas for Gate 3.
- [Human](https://github.com/shannonmcgivney/human-writing) takes the AI tone out of ad copy.

## Credit

The four planning steps come from a Reddit for Business reel, ["Your campaign starts before you hit launch"](https://www.instagram.com/p/DfS2QS_ghOJ/). The consent rule, the numbers and the brief format are ours. The thresholds are starting rules of thumb, not legal or financial advice.

By McGivney Media.
