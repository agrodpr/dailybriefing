# Morning Briefing — Daily Pipeline

This repo is updated once a day by a **GitHub Action**
(`.github/workflows/daily-briefing.yml`), which runs
`scripts/generate-briefing.mjs`. It writes one new file per day and updates
the manifest that the reader (`index.html`) uses to discover briefings — in
a single atomic commit.

Before 2026-07-27 this ran as a scheduled Claude Code Routine. See
"Why this moved into the repo" below.

**Known failure modes, in order of severity:**

1. **2026-06-28: no repo write access at all.** The routine reported it
   could not push anything — `briefings/2026-06-28.html` was generated but
   lost, since it only ever existed in that session's transcript. Likely
   cause: the Claude GitHub App's repository grant for `agrodpr/dailybriefing`
   got narrowed or dropped, possibly from a `/web-setup` re-auth done from a
   different device/session selecting a different repo set. **This is a
   GitHub-App-connection problem, not something fixable by editing this
   repo.** Check at claude.ai/code/routines → the routine → Repositories,
   and at github.com → Settings → Applications → Installed GitHub Apps →
   Claude → Configure, that `agrodpr/dailybriefing` is still listed in both
   places before each session that's supposed to write here.
2. **2026-06-16 through 2026-06-27 (recurring): manifest update silently
   skipped.** The routine wrote `briefings/YYYY-MM-DD.html` correctly but
   never touched `briefings/index.json`, so those briefings existed in the
   repo but never appeared in the reader. This happened repeatedly even
   after Step B was rewritten as an idempotent resync — rewriting the
   *instructions* didn't help because nothing was forcing them to run.
   The fix below removes the failure mode structurally: Step A and Step B
   are now **one atomic commit**, so it is no longer possible to write the
   HTML file without also updating the manifest.

   **Root cause found 2026-07-02.** The live routine prompt was inspected
   directly and never touched `index.json` at all: its commit step was a
   single-file `PUT /contents/briefings/YYYY-MM-DD.html` followed by the
   literal instruction *"Do NOT create any other files."* The manifest was
   never skipped by accident — the prompt actively forbade writing it. The
   atomic Step A+B commit in this doc had only ever been documentation; it
   was finally ported into the routine prompt on 2026-07-02 (the same
   revision that expanded coverage to 26 stories across 9 sources and added
   the mobile-safety block and correct Slack channel). The manifest now
   advances on every run by construction.

## Why this moved into the repo (2026-07-27)

Four *different* root causes in roughly a month, each outside version control:

| When | Symptom | Root cause |
|---|---|---|
| Jun 16–27 | Manifest never updated; briefings invisible | Routine prompt literally said "Do NOT create any other files" |
| Jun 28 | Nothing pushed at all | GitHub App repo grant dropped |
| ~Jul 12 | Landed on `claude/briefing-2026-07-12`, never deployed | "Allow unrestricted branch pushes" toggled off |
| Jul 13–16 | Nothing reached the repo in any form | Never diagnosed |

Every fix closed its own hole, but the next outage came from a different
link in the chain. The common factor: the schedule, prompt, permissions,
and repo grant all lived in mutable, un-versioned config, while the one
part under change control — this repo — was the part that kept working.
Moving the pipeline here makes the whole chain diffable, reviewable, and
loudly red on failure.

**Design rules that follow from that history:**

1. **One atomic commit.** `git add briefings/` stages the HTML and the
   manifest together; they can never be split (failure mode #2).
2. **No LLM, no API key.** Feeds → selection → render → manifest → commit
   is entirely deterministic. Summaries are the publishers' own feed text;
   "on your radar" is a keyword match; the editor's note is generated from
   the day's counts and which radar categories fired. Nothing here can
   rate-limit, refuse, hallucinate, or bill. The tradeoff, accepted
   deliberately: summaries read like feed blurbs rather than curated prose,
   and there is no "Worth Skipping Today" section.
3. **Radar keywords are config, not code.** Tune `radar_keywords` in
   `briefings/sources.json`. Matching is case-insensitive with word
   boundaries and an optional plural, so `kev` won't fire on "Kevin" and
   `bank` won't fire on "Bankruptcy".
4. **Additive manifest resync.** Existing entries are preserved; only
   missing dates are appended (older briefings use different markup).
5. **Abort rather than ship empty.** Zero fetched stories exits non-zero
   instead of committing a hollow briefing.
6. **Rebase-retry on push.** `main` may be touched concurrently.

### Ported vs. not ported

The Routine's prompt is archived verbatim at `docs/legacy-routine-prompt.md`.
Nothing executes it — it is the original spec. Where the Action deliberately
differs:

| Prompt step | Status in the Action |
|---|---|
| 9 sources, resilient to dead feeds | ✅ 15 sources (adds CISA KEV, Fortinet, SANS, MSRC, HIPAA, Banking, Puerto Rico) |
| AWS/Azure US-region service health, auto-flagged | ✅ `status-rss` type; filters by region token, drops resolved and >24h items; failed fetch = "no incidents" |
| "✓ All monitored US regions operating normally" when quiet | ✅ |
| Mobile-safety `<style>` block ending `<head>` | ✅ enforced every run |
| Atomic HTML + manifest commit | ✅ native git, not 8 API calls |
| Manifest self-heal | ✅ unbounded (prompt capped it at 7 days) |
| Never push to a `claude/` branch | ✅ pushes to `main` with rebase-retry |
| Slack notification | ✅ optional; bot token or webhook |
| "⚡ On Your Radar" flags | ⚠️ keyword match (`radar_keywords`) rather than model judgement |
| Editor's note | ⚠️ generated from counts + which radar categories fired |
| Story summaries | ⚠️ publisher's feed text, not rewritten prose |
| Cloud sub-sections B) Deprecations and C) New & Noteworthy | ❌ not implemented — cloud blog posts render as ordinary cards |
| "Worth Skipping Today" (5 items + reasons) | ❌ not implemented — needs editorial judgement |
| Fixed 26-story distribution | ❌ counts come from per-source `target` in `sources.json` |
| Engadget | ❌ `target: 0` (deprioritised in sources.json, predates this change) |

The ⚠️/❌ rows are all consequences of removing the LLM. Re-enabling an
optional enrichment step would close them, but it must stay best-effort so it
can never block the deploy.

### Operating it

- **Schedule:** `10 11 * * *` UTC (~07:10 AST).
- **Manual run / backfill:** Actions → Daily Briefing → *Run workflow*,
  optionally passing a `date` (`YYYY-MM-DD`) to regenerate a specific day.
- **Secrets:** none required. Slack is optional — set **either**
  `SLACK_BOT_TOKEN` (an `xoxb-…` Bot User OAuth Token with `chat:write`,
  from the Slack app's *OAuth & Permissions* page; the bot must be invited
  to the channel) **or** `SLACK_WEBHOOK_URL` (from *Incoming Webhooks*).
  The bot token wins if both are set, and the step is skipped entirely when
  neither is. Channel defaults to `C0BACLM772M` (#dailybriefing); override
  with a `SLACK_CHANNEL` repository *variable*.

  Note the app's *Basic Information* credentials (Client ID/Secret, Signing
  Secret, Verification Token) and app-level `xapp-` tokens are **not**
  usable here — those are for OAuth flows, request verification, and Socket
  Mode, not for posting messages.
- **Local dry run:** `node scripts/generate-briefing.mjs 2026-07-27`.
- **Tuning sources:** edit `briefings/sources.json` (`target: 0` disables a
  source). Presentation lives in `scripts/assets/briefing.css`.

## Sources and distribution (as of 2026-07-02)

Nine sources are fetched with native `fetch()` — HN (Algolia API),
BleepingComputer, The Register (Atom), Dark Reading, Engadget, the AWS and
Azure blogs (RSS), plus two US-region service-health feeds: AWS
(`status.aws.amazon.com/rss/all.rss`) and Azure
(`azurestatuscdn.azureedge.net/en-us/status/feed/`). A dead feed is skipped,
not fatal; a failed status feed means "no incidents." 26 stories total:
HN 3 · BleepingComputer 4 · The Register 3 · Dark Reading 3 · Engadget 2 ·
Cloud 11 (AWS ~6 / Azure ~5). The cloud block is sub-bucketed into **Service
Health · US Regions** (active US-region incidents, auto-flagged; a muted
"all operational" line when quiet), **Deprecations & Migrations**, and **New
& Noteworthy** — filled in that priority order to reach 11.

## Recovered July 2026 briefings, and a correction (2027-01-02)

Nine briefings generated in July 2026 never reached `main`: they were pushed
to auto-named `claude/focused-tesla-*` branches when the Routine could not
push to `main`, and stayed there. They are now restored:

`2026-07-05`, `07-06`, `07-07`, `07-08`, `07-16`, `07-19`, `07-23`, `07-24`,
`07-27`. July goes from 18 to 27 of 31 days on the site.

The files were intact — 26 cards each (22 on 07-27), mobile-safety CSS block
present, editor's note present. `resyncManifest` derived the nine entries
from the HTML with zero drift across the 185 entries already there. Two
things had to be fixed for that to produce correct entries:

- **`decodeEntities` did not handle named entities.** Six of the nine
  taglines use `&middot;` rather than a literal `·`, so `taglineOf` could not
  find the separator and stored the entire line — "Your daily intelligence
  feed &middot; Sunday" — as the `weekday`. `&middot;`, `&mdash;`, `&rarr;`,
  `&ldquo;`/`&rdquo;` and friends are now decoded (`&amp;` still last, so
  `&amp;middot;` is not decoded twice). Over 2,100 occurrences of these
  appear across the published corpus.
- **The card-count regex**, fixed earlier the same day, is what lets these
  pre-July-26 files (`class="card hn"`) count 26 instead of 0.

**Correction to commit d080cf9.** That commit claims "Jump to source" was
dead in every browser, on the grounds that generated cards carry no `src-*`
class and their only chip is `chip radar`. That is wrong: `renderCard` does
emit a source chip (`<span class="chip" style="--source-color:…">`), which
`cardSourceKey`'s chip fallback matches correctly. Verified afterwards by
loading the pre-fix `index.html` against a real briefing: 13 jump buttons,
as expected. The nav looked empty in the bug reports only because the frame
had been navigated cross-origin by the `target`-less link — the one real
bug. The `src-*` class and `--source-color` fallback added by that commit
are harmless redundancy and are kept; the count-regex change it made is
load-bearing and is what this backfill relied on.

## Cross-day de-duplication (2027-01-02)

**The problem, measured.** Over the 21 briefings ending 2027-01-01, 287 of
679 story slots (42%) were stories that had already run on an earlier day.
Worst offenders ran for weeks straight:

| Days in a row | Story |
|---|---|
| 21 | `aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/` |
| 21 | `aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/` |
| 20 | `fortiguard.fortinet.com/psirt/FG-IR-26-292` |
| 18 | `aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview…` |
| 14 | `azure.microsoft.com/en-us/blog/strengthening-security-through-modernizat…` |

**Cause.** `collectCandidates` took each feed's top `target` items every
morning. Fast feeds (BleepingComputer, HN, Dark Reading) turn over daily so
this was fine; slow ones (the AWS and Azure blogs, Fortinet PSIRT) keep the
same items at the top of the feed for weeks, so the same top-N was re-picked
every day. Nothing was broken — the selection rule just had no memory.

**Fix.** `loadRecentUrls(iso, days)` collects every `http(s)` href from the
`dedupe_days` briefings before the date being generated, and
`collectCandidates` drops candidates whose normalized URL is in that set
*before* slicing to `target`. Slicing after the filter is the crux: a feed
whose top items all ran already now contributes its next-newest items rather
than contributing nothing.

Design notes:

- **Derived from published HTML, not a state file.** No new artifact to keep
  in sync with `index.json`, self-healing when a briefing is regenerated, and
  it worked retroactively the first time it ran.
- **The current date's own file is never read**, so regenerating a date
  re-picks freely instead of de-duping against itself.
- **URLs are normalized** (`normalizeUrl`): protocol and `www.` folded, case
  folded, fragment and trailing slash dropped, `utm_*`/`ref`/`fbclid`/`gclid`
  stripped — so the same story arriving with different attribution is still
  recognised. Unparseable values pass through as-is rather than throwing.
- **Service-health items are exempt.** An open incident is still news.
- **Candidates are sorted by source order** before a within-run dedupe pass,
  so two feeds covering one CVE yield one card and a run is reproducible.
- **`dedupe_days: 0` disables it** and restores the old behaviour exactly.

**Consequence to expect:** `target` became a ceiling rather than a quota.
On a quiet day the briefing is shorter than it used to be. That is the
intended trade — the old length was partly padding the reader had seen.

## Step A+B — Generate the briefing and resync the manifest, as one commit

Do this as a single multi-file commit via the Git Data API, not two
separate `PUT /contents` calls. Two separate calls is exactly how this has
failed before — if the session is interrupted, hits a rate limit, or simply
stops after step one, the HTML file lands without the manifest update.
One commit makes that impossible.

1. `GET /repos/{GITHUB_REPO}/git/ref/heads/{GITHUB_BRANCH}` → `latest_commit_sha`.
2. `GET /repos/{GITHUB_REPO}/git/commits/{latest_commit_sha}` → `base_tree_sha`.
3. `GET /repos/{GITHUB_REPO}/contents/briefings?ref={GITHUB_BRANCH}` — list
   every `briefings/YYYY-MM-DD.html` file that currently exists.
4. `GET /repos/{GITHUB_REPO}/contents/briefings/index.json?ref={GITHUB_BRANCH}`
   — read the current manifest.
5. Build the new manifest by **resyncing from the directory listing**, not
   just appending today's entry — that way a previously-missed day also
   self-heals in the same commit:
   - For today's new file plus any `.html` file in the listing from step 3
     with no matching `"date"` entry in the manifest, extract:
     - `weekday` / `label` from the `<div class="tagline">` text
     - `note` from the `editors-note` element (markup varies day to day —
       check `<p>`, `<div>`, and `<section>` with that class)
     - `flagged` = count of `on your radar` chip occurrences (case-insensitive)
     - `stories` = count of story cards (usually 26)
   - Add one manifest entry per missing date (schema below), sort the
     `briefings` array newest-first by date, and update the top-level
     `"updated"` field to the current UTC timestamp.
   ```json
   {
     "date": "YYYY-MM-DD",
     "file": "briefings/YYYY-MM-DD.html",
     "weekday": "{Day}",
     "label": "{Month DD, YYYY}",
     "stories": 26,
     "flagged": {N},
     "note": "{Editor's note, 2-3 sentences summarizing the day's themes}"
   }
   ```
6. `POST /repos/{GITHUB_REPO}/git/blobs` once for the new HTML content and
   once for the new `index.json` content (base64).
7. `POST /repos/{GITHUB_REPO}/git/trees` with `base_tree = base_tree_sha`
   and both files: `briefings/YYYY-MM-DD.html` and `briefings/index.json`,
   each pointing at its blob `sha`, `mode: "100644"`.
8. `POST /repos/{GITHUB_REPO}/git/commits` with the new tree `sha`, parent
   = `latest_commit_sha`, message `"Morning Briefing YYYY-MM-DD"`.
9. `PATCH /repos/{GITHUB_REPO}/git/refs/heads/{GITHUB_BRANCH}` with the new
   commit `sha` to move the branch forward.

If any step fails, nothing has been pushed yet — steps 6-9 only take effect
at step 9. There's no partial state to clean up.

### Required: mobile-safety CSS in every generated briefing

Every `<head>` must end with this exact block (after the page's own
`<style>`), regardless of the rest of that day's markup or class names.
Without it, the masthead `<h1>` (commonly styled at a fixed 80px with no
responsive sizing) overflows narrow viewports and the whole page becomes
horizontally scrollable — on iOS this causes the page to visibly slide
side to side while scrolling vertically. This was found and patched on all
existing briefings on 2026-06-30; it must not be reintroduced.

```html
<style>
html,body{overflow-x:hidden;overscroll-behavior-x:none;touch-action:pan-y;}
h1{font-size:clamp(32px,11vw,80px)!important;word-break:break-word;}
*{max-width:100vw;}
</style>
</head>
```

## Step C — Slack + console summary

Slack posts go to the **`dailybriefing`** channel (channel ID
`C0BACLM772M`). An earlier prompt targeted a `morning-briefing` channel that
does not exist in the workspace, so every run fell back with a warning — the
corrected channel name is part of the 2026-07-02 prompt revision. Console
summary prints the per-source counts, the number of US-region cloud
incidents, and the flagged count.

## Backup Routine — manifest resync (runs at 7:20 AM daily)

Because Step B has repeatedly been silently skipped even after documentation
changes, a second Claude Code Routine at 7:20 AM acts as a safety net: it
checks whether `briefings/index.json` is in sync with the actual files in
the repo and commits a correction if needed. Create this at
claude.ai/code/routines as a separate daily schedule. Use this exact prompt:

---

Read `briefings/index.json` and list the files under `briefings/` in the
`agrodpr/dailybriefing` repo (default branch). For each `briefings/YYYY-MM-DD.html`
that exists in the repo but has no matching entry in the manifest, add one entry
following this schema:
```
{"date":"YYYY-MM-DD","file":"briefings/YYYY-MM-DD.html","weekday":"…","label":"Month DD, YYYY","stories":N,"flagged":N,"note":"…"}
```
Extract `weekday` and `label` from the `<div class="tagline">` text, `note` from
the `editors-note` element (check `<p>`, `<div>`, and `<section>` with that class),
`flagged` from the count of "on your radar" chip occurrences (case-insensitive),
and `stories` from the count of `.card` elements.

After building the corrected manifest, commit **only `briefings/index.json`** via
the Git Data API as a single atomic commit (GET ref → GET commit → POST blob →
POST tree with base_tree → POST commit → PATCH ref). Do not touch any HTML files.
If the manifest is already fully in sync, do nothing and exit cleanly.

---

This routine is intentionally read-only except for `index.json`. It is safe to
run even if the primary briefing routine has already run that morning.

## Schema note

`briefings/sources.json` describes a newer v2 schema (30 stories across 14
sources, heat-ranked ordering, additional radar categories). The current
generator follows a 26-story / 9-source layout with a sub-bucketed cloud
block (see "Sources and distribution" above). Fully migrating to the v2
sources.json schema is a separate, larger change — not done by this doc.
