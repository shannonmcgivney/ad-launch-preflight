---
name: ad-launch-preflight
description: A pre-spend checklist for any paid ad campaign (Reddit, Meta, LinkedIn, Google, TikTok) that settles five things before a dollar goes out - one objective with a target number, measurement that works (Pixel + Conversions API, tested, deduplicated, and waiting for cookie consent), enough creative variety to learn from, an audience that fits the goal (interests, keywords, communities), and a written watch-list of the numbers and decision rules you will act on after launch. Ends in a one-page launch brief marked GO or FIX FIRST. Use when someone says "I'm about to run ads", "launch a campaign", "boost this post", "Reddit ads", "set up a Facebook/Meta campaign", "how should I set up my ads", "pixel and CAPI", "what should I track", "ad budget for the cohort", or is promoting a cohort, course, webinar, app or lead magnet with paid spend, even if they don't call it a checklist. Not for reading results of ads already running.
---

# Ad launch preflight: get it right before you spend

**Why (teach it this way):** most wasted ad money is spent in the first week, on campaigns that went live with a fuzzy goal, broken tracking or one ad. You can't fix any of that afterwards, because the data you'd need to fix it was never collected. So the work happens *before* launch. Reddit's own ads team puts it as "a little more planning upfront = easier optimization later." The point isn't more data. The point is knowing, before launch, **which number you're watching and what you'll do when it moves.**

Source: Reddit for Business reel, "Your campaign starts before you hit launch" (instagram.com/p/DfS2QS_ghOJ). The steps below are its four, plus one rule the reel doesn't mention but which decides whether pixel tracking is legal: the pixel waits for cookie consent.

Not legal or financial advice. The number thresholds below are starting rules of thumb; replace them with your own once you have history.

## Run it

Ask for, or read from context: what's being promoted, the landing page URL, the platform(s), the budget and run dates. Then work through the five gates in order. Each gate has a pass test. Don't skip one because "we'll sort it out after launch": that's the failure this skill exists to stop.

### Gate 1: One objective, one number

- **One objective per campaign:** awareness, traffic, leads, or sales/sign-ups. Pick the platform objective that matches it, because the platform optimizes delivery for whatever you choose. A "traffic" campaign finds clickers, not buyers.
- **One primary conversion event** that the objective counts (for example `Lead` on the thank-you page, or `Purchase` on enrollment). Write its exact name.
- **A target:** the cost per result you can afford (target CPL or CPA) and why, worked backwards from price and close rate. Example: course seat $500, 1 in 10 leads enrolls, so a lead is worth $50 at most; target CPL $25.
- **Budget check:** budget ÷ target cost per result ≈ how many results you'll get. Under ~20 results per ad set during the test, you won't learn much; cut ad sets or raise budget.

**Pass:** one sentence like "Get webinar sign-ups (Lead) at ≤ $25 each; $750 over 14 days ≈ 30 leads."

### Gate 2: Measurement works and waits for consent

Set this up and *test* it before launch. A pixel that never fired means a week of spend you can't read.

1. **Pixel** on the landing page and the conversion page, firing the event named in Gate 1.
2. **Conversions API (CAPI)**, the server-side copy of the same event (Reddit, Meta, TikTok and LinkedIn all have one). It catches conversions that browsers block.
3. **Deduplication:** pixel and CAPI send the same `event_id` (or the platform's equivalent) so one sign-up isn't counted twice.
4. **Test conversion:** do one real test sign-up, then confirm it shows in the platform's events/test tool once, with the right event name.
5. **UTMs** on every ad URL (`utm_source`, `utm_medium=paid`, `utm_campaign`, `utm_content` = the creative's name) so your own analytics and CRM can check the platform's claims.
6. **Consent:** the pixel must not load until the visitor clicks Accept, and CAPI must check the same stored choice before sending. Check it: open the landing page in a fresh private window, open DevTools → Network, and confirm nothing goes to the ad platform's domain before you click Accept. If the `consent-preflight` skill is installed (github.com/shannonmcgivney/consent-before-tracking), run it; if anything fails, fix it with `consent-gate` first. No raw emails or full URLs with personal data in events; hashed identifiers only where the visitor consented. Keep pixels off course and lesson pages that play video (VPPA risk).

**Pass:** test event seen once, in the right place, and nothing tracks before Accept on the landing page.

### Gate 3: Enough creative variety to learn something

- **3 to 5 ads that differ in their idea**, not just colour or wording. Different hooks, different angles (for example Mistake, Myth, Client story, Reframe, Problem, Prescription, Origin story; the `content-angles` skill at github.com/shannonmcgivney/content-angles writes these) or different formats (talking head, screen demo, image + text).
- Give each ad a one-line **hypothesis** ("Myth angle beats Problem angle for HR managers") and a name that goes in `utm_content`.
- Match the platform: Reddit ads read like a post, so plain, useful and honest beats polished. Cut anything that sounds like AI wrote it (the `human` skill at github.com/shannonmcgivney/human-writing does this pass).
- Put proof in the ad (a number, a result, a short story); no promises you can't back up.

**Pass:** at least 3 named ads with distinct ideas and a hypothesis each.

### Gate 4: The audience makes sense for the goal

- Write who it's for in one line (role, problem, place). Then pick the platform's targeting that reaches them:
  - **Reddit:** communities (subreddits where they ask about the problem), interests, and keywords from conversations. Read the community's rules and recent top posts before targeting it.
  - **Meta / LinkedIn / TikTok:** interests, job titles or industries, lookalikes from a customer list (only with a lawful basis for uploading that list).
- **Exclusions:** current students, customers and staff; past converters for a sign-up campaign.
- **Location** matches where you can actually serve (for example, a state-funded program means targeting that state only).
- **One audience idea per ad set**, so the results tell you which audience worked. Not so narrow that the platform can't spend (the platform will warn about size).

**Pass:** a one-line audience, its targeting, its exclusions, and a reason it fits the objective.

### Gate 5: Write the watch-list before launch

Decide now what you'll look at and what you'll do, so post-launch decisions are rules, not moods.

- **Primary metric:** the cost per result from Gate 1.
- **Guardrails** (2 or 3): click-through rate, landing-page conversion rate, frequency, and lead quality (did the leads answer, show up, enroll?).
- **When to look:** a first check after ~3 days or ~1× target CPA spent per ad, a real decision at day 7, then weekly. Don't edit daily: every edit resets the platform's learning.
- **Decision rules, with numbers**, for example:
  - Ad has spent 2× target CPA with zero conversions → pause it.
  - Ad set at or under target CPA for 7 days → raise its budget by about 20%.
  - CTR fine but landing-page conversion under ~10% → fix the page, not the ad.
  - Frequency above ~3 with rising cost → refresh creative.
- **Who checks and where it's logged.** After launch, read results against this watch-list, not against whatever the dashboard highlights.

**Pass:** the rules are written down with numbers and dates.

## Output: the launch brief

Fill `assets/launch-brief.md` and save it next to the campaign's other files (or show it in chat). Keep it to one page.

```
AD LAUNCH PREFLIGHT: <campaign> on <platform>  - GO / FIX FIRST   (<date>)
1 Objective   ✅/❌  <the one sentence>
2 Measurement ✅/❌  <test event seen? dedup? consent-preflight result>
3 Creative    ✅/❌  <n ads, names>
4 Audience    ✅/❌  <one line + exclusions>
5 Watch-list  ✅/❌  <primary metric + first decision date>
Fix first: <failing gates, Gate 2 first: it can't be fixed after the fact>
```

- **All five pass:** GO. Launch, then put the first check date in the calendar.
- **Gate 2 fails:** don't launch. Spend without measurement can't be read, and tracking before consent is a legal risk.
- **Others fail:** fix them first; each takes minutes, not days.

## Teaching notes (for instructors)

- Lead with the one sentence from Gate 1. Most students can't say it, and that's the lesson.
- Show a test conversion arriving in the platform's events tool live. Then show the same page in a fresh tab with the pixel waiting for Accept. Measurement and consent are one lesson, not two.
- Have Claude draft five creative angles, then have the student write the hypothesis for each themselves.
- The watch-list is the part people skip. Make them write the pause rule before they're allowed to launch.
