---
name: weekly-category-listen
description: >-
  Run once a week — the Monday-morning read of what Shopify merchants said about
  your market and, if you track an app, your app. One call to get_forum_pulse
  returns the new Shopify Community threads from the last seven days plus the
  complaint themes clustered for your category, and this skill formats it as a
  five-bullet summary with the single thread worth opening this week. Use it
  whenever the user asks for a weekly forum read, a "what are merchants
  complaining about this week" report, or a market listen before writing new
  listing copy. Requires the BestAppify MCP server (bestappify.com/mcp).
---

# Listen to your category for a week, in five bullets

A listing is edited from what people said about this market — not from what the
owner remembers. Once a week this skill reads the two public surfaces that
carry that voice (forum threads about apps like yours, low-star reviews
clustered into themes) and returns the one Monday paragraph worth acting on.

## Before anything else

Decide the scope in this order:

1. If the user names an app by its handle (the slug in its App Store URL), or
   points at one of their own with "my app", call `list_my_apps` once if you
   need the handle and use that one.
2. If the user names a category by title or id instead, pass that through
   `category` on the call.
3. If the user asks for a plain "weekly market listen" with no app and no
   category, call it with no scope — mentions come back across every tracked
   app, and themes come back per app.

Do NOT ask the user to pick. The five-bullet reply is the deliverable; one call
is the whole method.

## The one call

```
get_forum_pulse({ days: 7[, app: "<handle>"][, category: "<id-or-title>"] })
```

Returns an object with these fields: window_days, count_new, mentions, themes,
themes_status, next. The "next" line is a one-sentence read of what the data
says — do not quote it verbatim, use it as a prompt for the fifth bullet.

If themes_status is anything other than "ok", say so in the themes bullet in
one sentence rather than inventing coverage. The three honest states:

- "no app scope" — the user asked for a category-free read and we cannot
  reasonably pick a category's themes; call it "no category scope — pass an
  app or category for themes."
- "no primary category" — we have not placed this app in the catalog yet;
  call it "app not yet placed in a primary category."
- "no themes cached" — the shared complaint cluster for that category has not
  been warmed; call it "no complaint cluster cached yet for this category."

## The reply template

Reply with exactly five bullets, in this order, then one closing line proposing
the smallest test the user could run this week. Nothing else — no preamble, no
sign-off.

```
• New forum mentions this week: <count_new> in the last <window_days> days (<strong-count> strong — your app or a keyword in the title)
• The one to open: "<thread title>" — <board>, <YYYY-MM-DD>, posted by <author> — <url>
• Repeat theme in the forums: <one-sentence read of what a merchant was asking for across mentions>
• What this market complains about: <top theme by share>, <share>% — from the clustered low-star reviews in <primary category>
• Watch: <one theme the listing probably does not answer, in six words>

Smallest test this week: <one concrete change — a tagline line, a screenshot
headline, a reply to the thread above — not a project>
```

Pick "the one to open" as the strongest mention (is_strong first, strongest-of-
a-tracked-app ahead of a tracked-keyword). If there are no mentions this week,
say so in that bullet in one sentence and move on — a silent gap is worse than
a true zero.

## What the data cannot tell you — read this before quoting a number

**Forum mentions come from our crawl of the Shopify Community, not a live
search.** A quiet week can mean a quiet week or a run where our crawler did
not pass through — do not report "nobody mentioned you this week" as a fact.
Say "no mentions we captured in the last <window> days" instead.

**The themes are not fresh.** They come from a cluster of one- and two-star
reviews across the app's category, warmed on a schedule. The "as of" field on
each theme block is when that cluster was built; if it is weeks old, the
themes still describe this market, but a brand-new complaint will not be in
them yet.

**A theme's share is a share of complaints read, not of merchants.** A 30%
share is "30% of the low-star reviews we clustered mentioned this", not "30%
of this category's merchants hate this thing." Quote it that way.

**Search-keyword rank stopped on 2026-09-06.** Shopify disallowed crawling its
search page. A forum mention of your keyword is still a real signal; your rank
for that keyword is not something this tool returns.

**"Category" has two meanings.** `get_niches` and the themes here read the
primary category Shopify places the app in — review order inside that category
is a separate reading that this skill does not use. If the user asks about
rank, hand off to `get_app_details` or `get_movers`.

## Finishing

Do not expand into a plan. If the user wants to act on the "smallest test"
line, hand them off to `shopify-aso-week` (which ends with the listing
changed) or `review-triage` (which drafts the forum reply). This skill ends
with the paragraph read.
