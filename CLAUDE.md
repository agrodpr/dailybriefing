# dailybriefing — standing context

Static GitHub Pages site (no backend, no server-side code). A daily
**GitHub Action** (`.github/workflows/daily-briefing.yml`, running
`scripts/generate-briefing.mjs`) generates `briefings/YYYY-MM-DD.html`
and updates `briefings/index.json` in the same commit. See `PIPELINE.md`
for the exact process and known failure history.

This replaced a Claude Code **Routine** (editable only at
claude.ai/code/routines) that did the same job out-of-band. The Routine
was the source of ~a month of silent outages because everything that
could drift — schedule, prompt, branch-push permission, repo grant —
lived outside version control. If the Routine is still enabled, disable
it, or the two will race to write the same file.

## Hard constraints

- **`index.html` only ever reads `briefings/index.json`.** It never lists
  the `briefings/` directory. A `.html` file that exists in the repo but
  isn't in the manifest is invisible to readers. Any fix that touches one
  must touch the other in the same commit — never split them.
- **Every briefing's `<head>` must end with the mobile-safety CSS block**
  defined in `PIPELINE.md` (`overflow-x:hidden`, clamped `h1`, etc.). Past
  files had a fixed 80px `h1` with no responsive sizing, which made iOS
  rubber-band the whole page sideways on scroll. Don't reintroduce that.
- **`main` is touched directly by the live automation**, often mid-session.
  Always `git fetch origin main` and rebase/ff before merging — don't
  assume the base hasn't moved.
- **Never push to `main` without asking first**, even if a similar change
  was approved earlier in the conversation. Approval is scoped to the
  specific change discussed, not blanket. Work on a `claude/`-prefixed
  feature branch, push there, then ask before merging.
- **The pipeline now lives in this repo.** Schedule, prompt, and commit
  logic are in `.github/workflows/daily-briefing.yml` +
  `scripts/generate-briefing.mjs`, so they are diffable and reviewable.
  A failed run shows up red in the Actions tab instead of vanishing.
- **The generator is fully deterministic — there is no LLM call and no
  API key.** Summaries are the publishers' own feed text, and "on your
  radar" is a keyword match configured in `briefings/sources.json`
  (`radar_keywords`). This was a deliberate choice: no key to rotate, no
  spend, nothing that can rate-limit or refuse. If you ever reintroduce
  an LLM step, it must be optional enrichment that degrades to feed text
  — never something that can block the deploy.
- **A card's `class` and the manifest's story count are coupled.** Cards are
  emitted as `class="card src-<sourceKey>"`; `index.html`'s `cardSourceKey()`
  reads that class to build the "Jump to source" nav, and `resyncManifest`
  counts cards with a whitespace-token regex. Change the class and you must
  change the regex in the same commit, or every briefing records
  `stories: 0`. A plain `/class="card"/` match is what broke before.
- **Stories are de-duplicated across days.** `dedupe_days` in
  `briefings/sources.json` (default 14) makes the generator skip any URL
  already published in that many previous briefings, reading them straight
  from the published HTML rather than a state file. Slow feeds (AWS/Azure
  blogs, Fortinet PSIRT) otherwise keep the same items at the top for weeks:
  before this, 287 of 679 story slots over 21 days (42%) were repeats, two
  AWS posts running 21 days straight. The filter runs *before* the per-source
  `target` slice, so a quiet feed digs deeper instead of going empty.
  Service-health items are exempt — an incident that is still open is still
  news. A source's `target` is therefore a ceiling, not a quota: a feed that
  published nothing new contributes fewer cards rather than padding with
  repeats.
- **Manifest resync is additive on purpose.** Existing `index.json`
  entries are preserved as-is and only missing dates are appended.
  Briefings from before 2026-07 use different markup, so re-deriving
  every entry zeroes out `stories` and blanks `weekday`/`label`.
- **Routines, by default, can only push `claude/`-prefixed branches** to
  this repo unless "Allow unrestricted branch pushes" is enabled. This
  is why the 2026-07-12 briefing landed on a branch and never deployed.

## If briefings stop appearing on the site

1. Check `briefings/index.json` — is the latest date actually listed?
   (Most common cause: manifest update silently skipped.)
2. Check whether the `.html` file exists in the repo at all — if Slack
   says it was generated but it's missing from `main`, suspect a
   repo-access/permissions problem (see PIPELINE.md's 2026-06-28 case),
   not a code bug. That's fixed at claude.ai/code/routines → Repositories
   and github.com → Settings → Applications → Installed GitHub Apps →
   Claude → Configure — not by editing this repo.

## Read/unread tracking

Implemented client-side via `localStorage` in `index.html` (`READ_KEY =
"mb_read_dates"`). Per-browser/device only, no sync. This is intentional
— there's no backend or per-user accounts to do better, and a pageview
analytics tool (GA etc.) wouldn't capture "did *this* visitor read *this*
date" anyway.
