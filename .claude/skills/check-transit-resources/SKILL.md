---
name: check-transit-resources
description: >
    Triage the "Check Transit Resources" GitHub Action result and judge whether
    any GTFS resource definition needs updating. Primary trigger: the message
    contains a GitHub Actions run URL for this repo
    (github.com/F88/athenai-transit/actions/runs/<id>) — in ANY form: the URL alone,
    "check <url>", or a request sentence plus the URL (e.g. "更新が必要か見て <url>",
    "チェックして <url>"). Also triggers on "check transit resources", a
    check-transit-resources.yml workflow run, or asking whether adopted GTFS feeds
    are out of date. READ-ONLY triage: never edit definitions, never auto-update.
    The ONLY file it writes is TRANSIT-RESOURCES.md (persisted triage snapshot).
---

# Check Transit Resources (update triage)

Read the result of the `.github/workflows/check-transit-resources.yml` GitHub Action
and produce a **first-pass judgment** of which GTFS resource definitions may need a
version bump. This skill only **reports**. It changes nothing except
`TRANSIT-RESOURCES.md`, the persisted triage snapshot (see step 4).

## Hard constraints (do not violate)

- **Judge from the GitHub Action output, not from local files.** The Action already
  resolved the ODPT Members Portal state and printed, per source, every remote sorted
  by `start_at` with the adopted one marked. Do not reconstruct that from
  `pipeline/workspace/state/**` or by parsing `downloadUrl` — read the run output.
- **Never auto-update a resource definition.** Do not edit any
  `pipeline/config/resources/**/*.ts`. Stop after presenting the triage and
  updating `TRANSIT-RESOURCES.md` (step 4) -- the snapshot file is the ONLY
  file this skill writes, and it is never committed by this skill.
- **The user reviews and decides on every new resource themselves.** Present the
  candidates; the user inspects the resource and decides whether to adopt. The decision
  to apply is the user's — not yours.

## Where the answer lives in the Action output

The Slack-extracted `[RESULT:*]` lines are a lossy summary — **do not judge from them
alone**, and do not trust their `INFO`/`KNOWN`/`[NEW]` tiers (the `[NEW]` marker only
means "absent from the previous snapshot"; a newer-than-adopted feed loses `[NEW]` after
one run). The authoritative data is the **full per-source block** in the run log / Job
Summary, printed by `printRemoteResources` (`pipeline/scripts/pipeline/lib/check-odpt-report.ts`):

```
=== kyoto-bus [CHECK] ===
  Remote:     59 resources, 9 currently valid (sorted by start_at desc)
    #1  date=20260617  start_at=2026-06-17  feed=2026-06-17 - 2026-09-30  in     uploaded=...
    #2  date=20260613  start_at=2026-06-13  feed=2026-06-07 - 2026-09-30  in     uploaded=... <-- LOCAL
    #3  date=20260607  start_at=2026-06-07  feed=2026-06-07 - 2026-06-12  after  uploaded=...
=== kyoto-bus [END] ===
```

Read it directly — and read the **whole** per-source block, not just the table:

- The `Remote:  N resources, M currently valid` header — **`M = 0` means nothing valid
  exists right now** (a critical signal, not "no update").
- `*** ... ***` lines are this source's warnings (e.g. `*** ADOPTED_EXPIRED`,
  `*** REMOTE_NO_VALID_DATA`).
- `Local feed: <from> - <to>` is the adopted feed's real validity window.
- Rows are sorted **`start_at` descending** (newest revision on top).
- **`<-- LOCAL`** marks the currently adopted resource (the reference point). Note its OWN
  status token — if LOCAL itself is `after`, the adopted feed is **expired**, even if it is
  row #1.
- The token before `uploaded=` is the **period status**: `in` (currently valid),
  `after` (expired), `before` (not started yet), plus `in-no-end` / `in-no-start` etc.
- Ignore `date=` for ordering — it is a display label, not the version order. The order is
  `start_at`, already applied for you.
- Some sources print only `Not available in Members Portal API` + a `Local:` / `Local feed:`
  line and **no remote table**. These are fetched from a fixed/latest URL (no `date=` param)
  and are **not version-tracked by this Action** — they are out of scope here, NOT critical.

## Procedure

### 0. Confirm the last update job finished cleanly (lightweight, do this first)

`check-transit-resources.yml` cannot version-track every source. As of 2026-08-07, of the
46 GTFS download targets, 9 print `Not available in Members Portal API` (fixed/latest URL,
no remote table) and 5 more are not in the checker's target list at all (`actv-nav`,
`chii-bus`, `hachiko-bus`, `itabashi-rin2-bus`, `vag-freiburg`) -- 14 sources with no
remote-side signal here. For those, a clean run of `upload-transit-data-to-vercel-blob.yml`
("Update Transit Data (Vercel Blob)", daily at JST 09:00) is the only health signal: they
are fetched from a fixed/latest URL, so a successful download IS the update.

**A `conclusion: success` on the run is NOT enough.** Partial failures keep the run green:
each `Warn on <step> partial failure` step only runs `echo "::warning::..."`, which exits 0.
The reliable signal is that every `Warn on *` / `Fail on *` step was **skipped** -- that is
exactly equivalent to "every pipeline step exited 0", including `Done: N uploaded, 0 failed`
from the Blob upload (`upload-data-to-blob.ts` sets exit 1 when `failed > 0`, exit 2 when
all failed).

```bash
RUN_ID=$(gh run list --workflow upload-transit-data-to-vercel-blob.yml \
  --repo F88/athenai-transit --limit 1 --json databaseId --jq '.[0].databaseId')
JOB_ID=$(gh api repos/F88/athenai-transit/actions/runs/$RUN_ID/jobs --jq '.jobs[0].id')
gh api repos/F88/athenai-transit/actions/jobs/$JOB_ID \
  --jq '[.steps[] | select(.name | test("^(Warn|Fail) on ")) | select(.conclusion != "skipped") | .name]'
```

An empty `[]` means no partial failure. Report it in ONE line (run date + conclusion +
"no partial failure") and move on to step 1. Two API calls, a few KB. Do NOT download the
update job's log for this -- it is ~2 MB / 18,000 lines, and the "read the FULL log" rule
in step 1 applies to the check job, not to this one.

**Only when the array is non-empty**, fetch the log and identify which source failed:

```bash
gh run view $RUN_ID --repo F88/athenai-transit --log 2>&1 > /tmp/update-run.txt
```

Read the `=== Batch Summary ===` block (per-source `OK` / failure list plus the
`Total: N sources, M succeeded, K failed` line) and the `Done:` / `ERR ` lines of the Blob
upload. The GitHub Job Summary markdown is NOT reachable from the REST API (the job object
has no `summary` field), so the log is the only source for those lines.

**Ignore the `validate:v2` warnings entirely.** `Calendar has expired services`,
`Calendar expires within 30 days` and `calendar.data.services is empty (0 services)` are
GTFS data-quality signals, not usability failures, and the validator reports them on
purpose -- its expiry check uses the EARLIEST `end_date` across all services
(`validate-data.ts`), so a single leftover past-season entry is enough to trigger it. That
is intended behaviour, not a bug: do not propose changing it. These warnings are never a
reason to bump a resource. Only a validate exit 2 (ERROR) matters, and that already fails
the run. See [[feedback_validate_warn_not_actionable]].

### 1. Resolve the run and read the FULL log — mandatory

The trailing number of a pasted `.../actions/runs/<id>` URL is the run id. If none is given,
default to the latest run.

Keep the resolved run id — the triage must end by printing its run URL
(`https://github.com/F88/athenai-transit/actions/runs/<run-id>`), so the user can open the
job result directly. See step 3.

**Read the entire job output, top to bottom — every source block in full. This is required,
not optional.** Do NOT judge from a `grep`-ed subset, from the Slack `[RESULT:*]` summary, or
from the Job Summary alone. Critical facts live OUTSIDE the table rows — e.g.
`Not available in Members Portal API`, `*** ADOPTED_EXPIRED`, the `N resources, M currently
valid` header, `Local feed:` — and a filter will silently drop them and make you judge a part.

```bash
# only when no URL/id was given (--json ... url gives the run URL to report in step 3):
gh run list --workflow check-transit-resources.yml --repo F88/athenai-transit --limit 5 \
  --json databaseId,url,createdAt,conclusion

# fetch the WHOLE log, strip only the CI line prefix, and READ ALL OF IT:
gh run view <run-id> --repo F88/athenai-transit --log 2>&1 \
  | sed -E 's/^check-resources\tUNKNOWN STEP\t[0-9T:.Z+-]+ //' > /tmp/check-resources-run.txt
# then read /tmp/check-resources-run.txt in full (it is ~30-40KB; do not truncate it).
```

A `grep` is allowed only as a navigation index AFTER you have read the whole output — never as
the input to the judgment.

### 2. Judge each source from its block, relative to the `<-- LOCAL` row

Check the cases **in this order** (the first match wins):

| What you see in the block                                                                                                                              | Category                     | Note                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Not available in Members Portal API` (no remote table)                                                                                                | **OUT OF SCOPE**             | Fixed/latest-URL source, not version-tracked by this Action. NOT critical — exclude from update judgment. Its health is covered by the step 0 update-job check, not here.                    |
| `*** ADOPTED_EXPIRED` / `*** ADOPTED_MISSING` / `*** REMOTE_NO_VALID_DATA` (= `[RESULT:ERROR]`; LOCAL status `after`; header says `0 currently valid`) | **CRITICAL — cannot update** | Adopted feed dead AND no in-period replacement. Decide disable-vs-leave (expired-data UX shows an empty timetable). This is what fails CI (exit 1). Applies even when `<-- LOCAL` is row #1. |
| LOCAL status is `in`, AND a row **above** `<-- LOCAL` has status `in` (or `in-no-end`/`in-no-start`)                                                   | **UPDATE CANDIDATE**         | A newer revision is valid _now_. Larger `start_at` gap above LOCAL = higher priority.                                                                                                        |
| LOCAL status is `in`, AND a row **above** `<-- LOCAL` has status `before` (future `start_at`)                                                          | **UPCOMING**                 | A newer revision exists but has not started; adopt on/after its `start_at`, not now.                                                                                                         |
| LOCAL status is `in`, and every row above it is `after` (or LOCAL is row #1)                                                                           | **No action**                | Adopted is already the newest valid revision. Rows below it are older.                                                                                                                       |

Caveat: a candidate whose `feed=` window is very short (e.g. ~5 days — a temporary /
special-period feed) can _shrink_ coverage if adopted. Flag the window; do not treat it as
a routine bump.

Uncertain on a borderline source? Re-run the checker for just that source instead of
guessing: `npx tsx pipeline/scripts/pipeline/check-odpt-resources.ts <source>` (prints the
same block live).

### 3. Present the triage and hand the decision back

Open with the ONE-line update-job status from step 0, then output a table grouped by
category (CRITICAL / UPDATE CANDIDATE / UPCOMING / No action), each row showing the source,
the adopted `start_at`, and the newer `start_at` + its `feed=` window from the block.
Include a **Watch** list under No action: sources whose adopted feed end date is within
30 days AND for which no remote resource newer than LOCAL exists yet; annotate the list
with `Re-check before <the day after the feed end>` (absolute date). Then
list the candidates and ask which (if any) the user wants to adopt after reviewing the
resource. **Do not edit any definition** — applying an approved
bump is a separate, user-initiated step (see "Applying an approved bump" below).

**End every triage with the run URL of the job you read** — always, whether the user pasted
it or you resolved the latest run yourself. Put it on the last line so it is easy to click:

```text
Source run: https://github.com/F88/athenai-transit/actions/runs/<run-id>
```

### 4. Persist the snapshot to `TRANSIT-RESOURCES.md` (repo root, git-tracked)

After presenting the triage, update `TRANSIT-RESOURCES.md`. It is a
latest-only snapshot: the file always reflects the most recent check, and
history lives in the GitHub Actions runs, not in this file.

- **Header**: `Checked at:` is MANDATORY on every write -- the current
  date AND time with UTC offset (e.g. `2026-09-01 11:46 +09:00`), plus the
  run's execution date-time in parentheses. Set `Source run:` to the run
  URL from step 3 (wrapped in `<...>`), and `Update job:` to the ONE-line
  status from step 0 INCLUDING that run's URL (wrapped in `<...>`) -- both
  CI runs this skill reads must stay traceable from the file.
- **`## Triage` section**: overwrite it with the same category table
  presented in step 3 (CRITICAL / UPDATE CANDIDATE / UPCOMING / No action).
  OUT OF SCOPE sources may be summarized in a single line. Use absolute
  dates only (e.g. `feed end 2026-09-30`), never relative ones ("expires in
  10 days") -- the file must stay interpretable when read later. Each
  source appears in EXACTLY ONE category (first match wins, same as step
  2). Write only facts read from the run plus concrete re-check dates;
  never predictions or interpretations (no "expect a new feed soon",
  no "by design").
- **Structure**: keep the file's established section layout -- the
  `## Trial Operation Notes` section (static caveats; leave untouched),
  the `## Snapshot` header block, the `Total:` line, the category
  subsections (`### CRITICAL` / `### UPDATE CANDIDATE` / `### UPCOMING` /
  `### No action` / `### OUT OF SCOPE`) with `(none)` for an empty
  category, the UPCOMING table columns (Source / Adopted / Newer /
  Adopt on/after), and the Watch paragraph under No action (criteria in
  step 3). Overwrite the content only; change the structure itself only
  on explicit user instruction.
- **`## Decisions / Pending` section**: NEVER overwrite or blank it.
  Preserve existing entries, with two exceptions: mark or remove an entry
  whose condition has resolved (e.g. an UPCOMING adoption that was applied,
  which the triage table now shows as adopted), and append decisions the
  user made in this session. Date-stamp every entry
  (e.g. `(decided 2026-09-01)`).
- **Do NOT commit the file.** The user decides when to commit -- typically
  together with the resulting `chore/update-resources-*` PR, or standalone.

The file is a convenience summary for humans and other agents; the
authoritative record is the run log. If the file disagrees with a newer
run, the run wins.

## Applying an approved bump (only after explicit per-source user approval)

Once the user names the sources and dates to adopt (e.g. "keio-bus -> date=20260724"):

1. **Update the three-field set** in `pipeline/config/resources/gtfs/{source}.ts`:
   the `date=` param of `downloadUrl`, `catalog.resourceUrl`, and `catalog.resourceId`.
   The CKAN resource UUID for the new date comes from the dataset page
   (`https://ckan.odpt.org/dataset/{dataset}` — the CKAN Action API returns HTML, so
   scrape the resource links; each title embeds the date, e.g. "京都バス-20260724").
   The `downloadUrl` date and `resourceId` must refer to the same version.
   - **Read CKAN pages cache-busted.** A fetch can return a stale copy of a dataset
     page (on 2026-12-05 one showed only an old revision while the new one was
     already published). Always add a throwaway query string, e.g.
     `https://ckan.odpt.org/dataset/{dataset}?_=<timestamp>`.
   - **Verify on the resource page, not just the list.** Open the chosen
     `.../dataset/{dataset}/resource/{uuid}?_=<timestamp>` and confirm its title date
     AND its download URL `date=` both equal the version being adopted.
   - **A missing revision is a re-read, not a verdict.** If the check run lists a
     revision (Members Portal) that the CKAN page does not show, fetch the page
     again cache-busted before concluding CKAN lacks it. If it is still missing,
     report the mismatch to the user as-is; do not defer the source on a single read.
2. **Update `CHANGELOG.md`** under `[Unreleased]` / `### Changed`, one line per source
   in the established format: `- Data: {source} の GTFS resource を {date} 版へ更新。`
3. **Update `TRANSIT-RESOURCES.md`**: in `## Decisions / Pending`, record what was
   adopted (source + `date=`) and any explicit deferrals the user stated in the same
   session (e.g. "kyoto-bus は feed 窓が短いため見送り"), each date-stamped. Resolve
   any pending entry this bump fulfills. In `## Triage`, append
   `-> adopted date=X (YYYY-MM-DD)` to the affected row/line so the snapshot does
   not misread as still pending -- annotate ONLY; never delete rows or re-judge
   the table without reading a new run (the run stays the authority).
4. **Verify**: `npm run typecheck`.
5. **STOP and get explicit user confirmation before committing (RULE).** After editing
   the definition(s) + `CHANGELOG.md` + `TRANSIT-RESOURCES.md` and passing typecheck,
   show the exact diff and
   WAIT. Resource definition changes are ALWAYS committed only after the user explicitly
   approves *this* commit — naming the sources/dates to adopt (step 0) authorizes the
   *edit*, NOT the commit. The user may still add more sources or revise values before
   committing. Never run `git commit` on a resource bump without that explicit go-ahead.
   See [[feedback_resource_update_human_confirmation]].
6. **Branch -> commit -> PR. NEVER commit resource definition updates directly on main.**
   Cut a fresh branch off main named `chore/update-resources-YYYYMMDD` (today's date).
   Fixed rule (user decision, 2026-07-25): version bumps are ALWAYS `chore`, even when
   triggered by a CRITICAL / expired source. A second bump branch on the same day gets
   a serial suffix (`chore/update-resources-YYYYMMDD-2`). The name deliberately has no
   "gtfs" in it — resource definitions cover more than GTFS. Adding a NEW source is a
   different job: the `add-gtfs-source` skill, on its own `feat/add-resources-YYYYMMDD`
   branch. Commit ONLY the edited resource definitions + `CHANGELOG.md` +
   `TRANSIT-RESOURCES.md` (never `pipeline/workspace/state/**` — CI owns those
   snapshots), push, and open a PR
   with the `resource` label (`gh pr create --label resource ...`).
   The user decides when to merge.
7. The data build itself is CI's job after merge (Blob upload workflow) — do not run
   the pipeline or any production workflow locally as part of the bump.

## Related

- `pipeline/scripts/pipeline/lib/check-odpt-report.ts` — `printRemoteResources` /
  `formatRemoteResourceLine`: the `<-- LOCAL`, `start_at`-sorted block this skill reads.
- `pipeline/scripts/pipeline/check-odpt-resources.ts` — the checker; run with a source name
  for a live single-source block.
- `pipeline/scripts/pipeline/lib/odpt-resources.ts` — `RemoteResource` (`startAt` is the
  sanctioned sort key; `date=` is not) / `getPeriodStatus` (the `in`/`after`/`before` token).
- `.github/workflows/upload-transit-data-to-vercel-blob.yml` — the update job checked in
  step 0; the `Warn on * / Fail on *` steps encode each pipeline step's exit code.
- `pipeline/scripts/pipeline/vercel-blob/upload-data-to-blob.ts` — `Done: N uploaded,
  M failed` and the exit-code contract behind the step 0 check.
- `pipeline/src/lib/pipeline/app-data-v2/validate-data.ts` — the calendar-expiry check whose
  warnings step 0 deliberately ignores.
- `gtfs-data-build` skill — building data after an approved version bump.
