---
name: setup-first-app
description: >-
  First-run setup for a BestAppify account that has an MCP connection but no app
  on it yet. Finds the user's Shopify app in our catalog, adds it to the
  account, and puts one keyword under daily watch — so the next conversation
  can actually answer "how is my app doing" instead of returning an empty list.
  Use whenever `list_my_apps` is empty, or the ask is "set up my app", "add my
  app", "I just connected, what next". Requires the BestAppify MCP server
  (bestappify.com/mcp) with write scope on the key; a read-only key will stop
  at step 1.
---

# Set the account up from inside the agent

A user who connected the MCP server from Claude or ChatGPT and never opened
the web dashboard has an account with no app on it. Every per-app tool —
rank reads, listing audits, keyword tracking — returns nothing until one is
added, and the dashboard path is the only one most users know about. This
skill closes that gap from inside the agent: search, add, measure one thing,
hand back.

## Before anything else

Call `list_my_apps`. If it returns at least one app, stop and use the
`shopify-aso-week` or `weekly-app-store-brief` skill instead — this one is
only for empty accounts.

If it returns an empty array, read the `hint` field — the server already
tells you the next tool. If the hint says `track_app` is unavailable, the
connected key is read-only; say so and stop, because every write step below
needs a read+write MCP key (the user generates one at
bestappify.com/dashboard/account).

## 1. Find the user's app in the catalog

Ask the user for the app's name or its App Store listing URL. Then call
`search_apps` with the name as `query` and `limit: 5`. Return the
matches with their handles, and let the user confirm which one is theirs.

If none of the five look right, `get_app_details` with the exact handle the
user believes is correct — handles are the part after `/listing/` in the
App Store URL, and a direct lookup is more forgiving than a name search.
Only move on with a handle the user has confirmed. Adding the wrong app is
visible everywhere on the account afterwards and costs one of the plan's
the plan's app slots to undo.

## 2. Add it to the account

`track_app` with the confirmed handle. The tool:

- reads the live App Store listing on the spot (name, rating, review
  count),
- inserts a row into the account's tracked apps,
- returns the apps-used and apps-limit counters so the user knows where
  they stand on their plan (free = 1 app, Growth = 3, Pro = 10).

If the response flags the app as already tracked, a teammate added the same app
already — accounts are team-wide. Say so and continue; the handle is still
usable from here.

If the tool refuses because the plan's app limit is reached, do not try
again with a different handle; point the user at the `upgrade-your-plan`
skill or at bestappify.com/dashboard/account.

## 3. Pick one keyword to watch

A tracked app with no tracked keyword is a listing with no measurement.
Ask the user for the one Shopify App Store search term they most want to
rank for — one, not five. Then `track_keyword` with that app handle and
term.

Do not pick a keyword for the user: a term the user did not choose is a
term they will not check back on. One term, confirmed, is better than five
you guessed.

If `track_keyword` refuses because the per-app keyword slot is full, the
account already has keywords on this app from a teammate — call
`list_my_apps` again with the handle and surface what is already under
watch instead of pushing another term.

## 4. Hand the conversation back

End with a short note the user can act on tomorrow:

- The app is now on the account as `<handle>`, tracked against the
  BestAppify crawl.
- The keyword's first position arrives with the next daily re-read (runs
  00:00–13:00 UTC), usually within a day.
- From here, the per-app tools work: `growth_briefing`, `audit_my_listing`,
  `get_keyword_rankings`. Suggest the `weekly-app-store-brief` skill as the
  natural next step once there is a position to read.

Do not run a listing audit or a rank read right now — none of the per-app
tools have anything to say on an app added two seconds ago, and the user
will read a null or zero as a failure of the product.

## What the data cannot tell you — read this before quoting a number

**A new tracked app has no history yet.** The first rank snapshot lands with
the next daily re-read, not immediately. If the user asks "where do I rank"
within the first day, say "not read yet" rather than reaching for the catalog
numbers — those are review order among the apps we hold, not Shopify's own
category page, and the two have been confused into false alarms before.

**Keyword positions stopped on 2026-09-06 for untracked terms.** Shopify
disallowed crawling its search page, so the bulk position store ends there.
A term the user just tracked gets a fresh read from the daily re-check; a
term they are only reading about through `get_keyword_opportunities` comes
from before 2026-09-06 and should be dated when you quote it.

**A handle is not always the name.** Shopify's App Store URL carries the
handle (`/listing/<handle>`), not the display name. `search_apps` searches
names and returns handles — always add by handle, and confirm back to the
user with the app's display name so a typo gets caught before step 2.

**One app and one keyword is the point.** Do not loop back and add a second
keyword to look thorough. This skill ends with the account measurable, not
exhaustive — the follow-up skills are the place for breadth.

## Finishing

End with three lines, in this order: the handle that was added, the keyword
now under watch, and the one tool to run tomorrow once the first position
has landed. Not a dashboard, not a report — three lines, so the user knows
the account is set up and what to come back for.
