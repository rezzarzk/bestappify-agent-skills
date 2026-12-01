---
name: ship-to-listing
description: >-
  Turn what the user just shipped in code into the App Store words that tell
  merchants about it — a changelog entry, a listing-copy suggestion, and one
  note on what rivals did meanwhile. Run it inside the app's git repository,
  after a release: "I just shipped, update my listing", "write the changelog
  for this release", "what should my listing say now", "ship to listing".
  Reads git history, so it is made for Claude Code (or any agent with a shell).
  Requires the BestAppify MCP server (bestappify.com/mcp), which is where every
  tool named here comes from.
---

# From code to listing

Developers ship a feature and leave the App Store page describing last
quarter's app. The changelog stays empty, the tagline never mentions the thing
merchants were asking for. This skill reads what actually changed in the
repository, then turns it into text the user pastes into Shopify — and stops
there.

## Scope / requires

- A shell in the app's git repository (Claude Code, or any agent that can run
  `git`).
- MCP server connected (every plan, free included). `list_my_apps` must return
  the app this repository builds.
- `propose_listing_rewrite` is on the paid plans (Growth / Pro) and costs one AI
  review from the day's cap. On free, step 4 falls back to
  `preflight_listing` on the current copy and the skill says so.

## 1. Which app, which release

Call `list_my_apps`. Match the repository to one handle — the package name,
the `shopify.app.toml` `name`, or ask the user. Never guess a handle from the
App Store: the tools below only act on apps on this account.

Find the last release in git:

```bash
git describe --tags --abbrev=0 2>/dev/null   # last tag, if the repo tags releases
git log <last-tag>..HEAD --no-merges --pretty='%h %s'
```

No tags? Ask the user for the date or commit of the last App Store release and
use `git log --since=<date>`. Do not invent a range; a changelog that lists
work from two releases ago is wrong in public.

## 2. Keep what a merchant would notice

Read the commit subjects (open a diff only when a subject is unclear). Keep
changes a merchant could see or feel: new features, new settings, fixed bugs
they would have hit, speed, new languages or integrations. Drop refactors,
dependency bumps, CI, tests, internal tooling and copy-only commits.

Write each kept change as one plain line from the merchant's side ("Bulk edit
now works on draft products", not "refactor BulkEditor to support drafts").
Show the user this list and let them strike anything before going on — they
know what is behind a flag and what is not live yet.

## 3. The changelog entry

`draft_release_notes({app, shipped: [...the lines the user kept...]})`.

It adds nothing to the brief. Anything too vague to publish comes back under
`omitted` with what it would need; ask the user for that detail rather than
filling it in yourself. Call it without `shipped` and it refuses on purpose — a
tagline change is not a release.

## 4. Does the listing still describe the app?

`get_app_details({app})` — the live tagline, description, categories and plans
as our crawl last read them.

If the release added something merchants search for, or the live copy now
promises something the code removed, draft the change:

- Paid plans: `propose_listing_rewrite({app, notes: "<one line on what just
  shipped>"})`, then `review_listing_draft({app, proposed_tagline, proposed_description})` on the
  result. Show the version the review did not flag.
- Free plan: `preflight_listing` on the current copy plus your own edit, and
  say plainly that the rewrite tool is on the paid plans.

Present it as a diff: the line live today, the suggested line, and the one
reason. If the release changes nothing a merchant would search for, say "the
listing is still accurate" — no rewrite is a valid result.

## 5. One rival note

`whats_changed({app, days: 30})` — listing changes from the rivals tracked
under this app over the same window. Pick the single change that matters most
to this release (a rival launched the same feature, or rewrote their tagline
around it) and say it in one line, with the date. If nothing relevant moved,
say so; do not pad.

## What the data cannot tell you — read this before quoting a number

**The live listing is as of our last crawl.** `get_app_details` reads the
catalog crawl, and tracked apps are re-read about nightly. An edit the user
made this morning may not show yet — ask before "fixing" copy they already
changed.

**Rival changes are dated by when our crawl saw them**, not when the rival
published. Say "seen on <date>", never "they changed it on <date>".

**A null rank means not captured, not unranked.** If the rewrite cites a
keyword position that is null, do not write the copy around it.

**Keyword positions stopped on 2026-09-06.** Shopify disallowed crawling its
search page; stored positions end there. The rewrite leans on GA4 search terms
where the app has a property linked.

**Commit messages are not release notes.** A commit can be reverted, behind a
flag, or not deployed. Step 2's list is the user's to confirm, not yours.

## Finishing

End with three blocks, in order:

1. **Changelog entry** — the text from `draft_release_notes`, ready to paste.
2. **Listing suggestion** — live line → suggested line → reason, or "the
   listing is still accurate".
3. **Rival note** — one line, dated, or "no rival moves worth answering".

Then: "Paste these into your Shopify Partner Dashboard listing editor yourself —
BestAppify never edits your listing." Shopify requires the developer signs in
to change the listing; everything above is a draft they paste.
