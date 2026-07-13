# Architecture

Internals of the three reusable workflows, for maintainers. The user-facing walkthrough is in the [README](../README.md). File references below are to `.github/workflows/` in this repo.

## Big picture

```
linear-loop.yml        Claude Queue → In Progress, opens PRs into staging
linear-merged-sync.yml In Progress  → Staging, on human merge of a loop PR
linear-promote.yml     Staging      → Done, on manual promotion to production
```

The three workflows never talk to each other directly. They are joined by two shared contracts:

1. **Linear statuses by exact name**, scoped to one team (`Claude Queue`, `In Progress`, `Staging`, `Done`).
2. **The PR body marker** `<!-- linear-issues: ABC-1,ABC-2 -->`, written by the loop and parsed by merged-sync.

## `linear-loop.yml`

Two jobs: `triage` (timeout 20 min) and `implement` (timeout 45 min, matrix fan-out, `needs: triage`).

### Job `triage`

**Step "Fetch queued issues (team-scoped)"** — pure bash/curl/jq, no Claude.

- Resolves the team via `teams(filter:{ key:{ eq:$k } })` including its `states { id name type }`. Hard error if no team matches the key.
- Resolves state IDs by exact name for **all four** statuses: `Claude Queue`, `In Progress`, `Staging`, and `Done`. Hard error listing every missing one. `Done` is only *used* by `linear-promote.yml`, but it's validated here so a misconfigured team fails on the first loop run rather than on the first promotion.
- Fetches queued issues: `issues(filter:{ state:{ id:{ eq:$queueStateId } } }, first:50, orderBy:createdAt)`. Linear returns newest-first, so the node list is `reverse`d when writing `queue.json` — processing is **FIFO, oldest queued issue first**. At most 50 issues enter a run; the rest wait.
- `count == 0` → `has_issues=false`, job exits green, `implement` is skipped by its `if:`. This is the "idle run" — one API call, no Claude.
- Otherwise writes `$RUNNER_TEMP/queue.json`: `{issues:[{id, identifier, title, url, description}]}` with **descriptions truncated to 600 chars** — enough for grouping; the implement job re-fetches full text.

Job-level outputs are `has_issues`, `matrix`, and `in_progress_state_id` (resolved once here, consumed by every implement leg's claim step). `team_id` is *not* exposed as a job output — implement never needs it, because it re-fetches issues by human identifier via `issue(id:)`.

**Step "Checkout (repo context for triage)"** and **"Group issues with Claude"** — both gated on `count > 1`. A single queued issue never invokes the triage agent (see the singleton fast-path below). The grouping step:

- runs `claude-code-action@v1` with `continue-on-error: true` — a failed or malformed triage must never kill the run,
- is restricted to `--allowedTools Read,Write,Glob,Grep --max-turns 10` on `triage_model`,
- tells Claude to *read* `queue.json`, inspect the checked-out repo, and *write* `groups.json`.

### The triage JSON contract

```json
{"groups":[{"issues":["ABC-1","ABC-2"],"ui":false,"slug":"example-slug"}]}
```

- `issues`: Linear identifiers from `queue.json`, each in exactly one group.
- `ui`: true only if verifying the change requires a rendered browser (visual/layout/styling/interaction). Copy, config, and logic changes are `ui: false`.
- `slug`: short kebab-case description, max 30 chars — it seeds the branch name.

### Step "Validate groups and build matrix"

Triage output is treated as untrusted. The validation is written so that *any* garbage degrades gracefully to one-group-per-issue rather than failing the run. Rules, in order:

1. **Singleton fast-path:** if `count == 1`, skip parsing entirely — one group per issue, `ui: false`, slug = lowercased identifier. (The triage agent didn't run anyway.)
2. **Parse & normalize** `groups.json` with jq (the whole pipeline runs under `2>/dev/null || GROUPS_JSON=""`, so anything unparseable falls through to rule 3):
   - `groups.json` is read via `--slurpfile` and must contain **exactly one JSON document** — a multi-document stream (an LLM-output / prompt-injection hazard) triggers `error(...)` and falls through to rule 3;
   - only entries whose `.issues` is an **array** survive;
   - within `.issues`, only **strings** survive, and only ones that match an identifier actually present in `queue.json` (**unknown-ID filtering** — triage cannot smuggle in issues that weren't queued); the surviving list is then passed through `unique`, de-duplicating repeats **within** a group (note `unique` also sorts the identifiers);
   - `ui` is coerced with `(.ui == true)` — anything but literal `true` becomes `false`;
   - `slug` falls back through `.slug // .issues[0] // "group"`, then is stringified, lowercased, `[^a-z0-9]+` runs collapsed to `-`, leading/trailing dashes stripped, truncated to 30 chars;
   - groups left with **zero issues are dropped**.
3. **Singleton fallback:** if parsing failed, or produced an empty array, emit a `::warning::` and use one group per issue (same shape as rule 1). This covers: triage step crashed, wrote nothing, wrote non-JSON, wrote multiple JSON documents, wrote `{"groups":[]}`, or every group was filtered away.
4. **De-duplication across groups, first occurrence wins:** a reduce pass tracks seen identifiers; each group keeps only its not-yet-seen issues, and a group emptied by de-dup is dropped. So if triage puts `ABC-1` in two groups, only the first keeps it.
5. **Cap with notice:** if more than `max_groups` groups remain, groups beyond the cap are cut and a `::notice::` lists the skipped identifiers. Those issues are **never claimed**, so they simply remain in Claude Queue for the next run — this is the overflow mechanism, not an error.
6. **Slug uniquification via index suffix:** every surviving group's slug gets `-<group index>` appended (`fix-header-0`, `fix-header-1`). Slugs become branch names (`claude/<slug>-<run_id>`), so they must be unique even if triage repeated a slug; the run ID additionally makes them unique across runs.

The result is persisted to `$RUNNER_TEMP/final-groups.json` and exported as a matrix: `{include:[{name: slug, issues: "ABC-1,ABC-2", ui: bool}]}`.

(Shell trivia encoded in a comment there: the intermediate variable is `GROUPS_JSON`, never `GROUPS` — `GROUPS` is a read-only bash special variable and assignments to it are silently ignored.)

### Claiming — why it happens per-group in `implement`, not in `triage`

There is no claim step in `triage` anymore. Each matrix leg claims **its own group's** issues as its second step — right after "Fetch issue details", *before* dependency install and Claude. For every issue in the group (UUIDs from the just-built `issues.json`): `issueUpdate(stateId: <In Progress>)` — hard error on failure, with a hint to check the API key's write scope — plus a `commentCreate` ("Claimed by an automation run… Grouped with …. A PR will follow shortly."). The In Progress state ID comes from the triage job output `in_progress_state_id`.

Why per-group, per-leg:

- **Crash-safety by default.** If a leg dies *before* its claim (checkout failure, unresolvable issue in the details fetch, lost runner), the group's issues never left **Claude Queue** — the next hourly run simply retries them. No stranded In Progress issues, no manual un-sticking. Claiming early *within* the leg (before install/Claude, which are the slow, flaky parts) keeps the pre-claim window as small as possible while preserving this property.
- **No double-pick risk.** The caller's `concurrency: { group: linear-loop, cancel-in-progress: false }` serializes whole runs (concurrency on a *called* workflow is not applied at the caller level, hence it must live in the caller), so no other run can fetch the queue while this run's claims are still pending.
- **Per-group blast radius.** `fail-fast: false` means a claim failure kills only that leg; other groups proceed. And because the details step has already succeeded by then, the leg's "Report result to Linear" step still fires, so the group's issues get a comment telling the human how to recover in either state.
- **Claim-after-validate still holds:** only issues in the final, capped matrix reach a leg, so overflow beyond `max_groups` is never claimed and stays queued.

The trade-off is one-directional: once claimed, any failure leaves issues **In Progress** — recovery for *claimed* issues is always "a human drags it back" (no auto-requeue; an hourly auto-retry of a deterministic failure would burn tokens forever). Failures *before* the claim self-heal via the next cron.

### Job `implement`

`strategy: fail-fast: false, max-parallel: 3`, one leg per group from the matrix. Steps:

1. **Checkout** the staging branch.
2. **"Fetch issue details and build the prompt"** — re-fetches each issue's *full* description via `issue(id: $ident)`; Linear's `issue(id:)` resolves **human identifiers** like `IYA-21` directly, no UUID lookup needed. Builds `issues.json` (id/identifier/title/url — used by the claim, PR, and report steps) and `issues.md` (the markdown fed to Claude). PR title: `"ABC-1: <title>"` for singletons, `"ABC-1, ABC-2: grouped fixes"` for groups, newlines flattened, truncated to 120 chars with `jq -Rr '.[0:120]'` — jq slices by codepoint, whereas GNU `cut -c` is byte-based and can garble UTF-8 titles.
3. **"Claim issues (move to In Progress)"** — see the section above.
4. **Node 22 + `install_command`.**
5. **UI-only steps:** install the Playwright Chromium build **matching the pinned MCP server** — `npm view "@playwright/mcp@<playwright_mcp_version>" dependencies.playwright` resolves the MCP package's own playwright dependency, and `npx -y playwright@<that version> install --with-deps chromium` installs the corresponding browser revision (mismatched revisions fail at runtime with "Executable doesn't exist"). Then start `dev_server_command` under `nohup`, poll `dev_server_port` up to 120 s, fail the leg (with the last 50 log lines) if it never comes up.
6. **"Compose Claude args":** base tools `Edit,Read,Write,Bash,Glob,Grep`; UI legs add `mcp__playwright` and an `--mcp-config` launching `@playwright/mcp@<playwright_mcp_version>` (the same pinned version as step 5 — never `@latest`) with `--headless --isolated`.
7. **"Implement with Claude"** — the prompt forbids all git operations (a later step owns them), mandates TDD ("first write or extend a test that fails, then implement until it passes"), requires running the `check_commands` before finishing, and — on UI legs — requires visually confirming the change through Playwright against the local dev server. It explicitly allows making no edits when no code change is needed.
8. **"Open a PR with Claude's changes":** branch `claude/<group-name>-<run_id>`, commit anything dirty as the configured git author, and — key detail — **skip the PR if `git rev-list --count origin/<staging>..HEAD` is 0** (Claude made no change ⇒ `pr_url` output is empty, and every later step is gated on `pr_url != ''`). Otherwise push and `gh pr create` with a body containing the issue links, the run link, human instructions, and the machine marker (see below).
9. **"Run checks and report as commit statuses":** for each non-blank line of `check_commands`, sets a `pending` commit status on the PR head SHA, runs the command with `bash -e`, then flips it to `success`/`failure`. Status context = `linear-loop/<name>` where `<name>` is the command's **last whitespace-separated token** stripped to `[a-zA-Z0-9_-]` (`npm run lint` → `linear-loop/lint`), falling back to `check-<i>`. Duplicate names are uniquified with a `-<command index>` suffix (tracked in a `SEEN` list), so two commands ending in the same word still get distinct statuses. **A failing check does not fail the job** (`set -uo pipefail`, no `-e` around the loop); the PR stays open with red statuses for a human to judge.
10. **Review:** `gh pr diff` into `pr.diff` (`id: diffprep`, `continue-on-error: true` — a transient `gh` failure must not kill the leg). The Claude review step runs only if diffprep succeeded, itself `continue-on-error` (tools `Read,Glob,Grep,Write`, 12 turns, `review_model`), and writes `review.md` with fixed sections (Summary / Correctness concerns / Test coverage & TDD compliance / Verdict, where Verdict ∈ "Looks safe to merge" / "Merge with caution" / "Needs changes"). The posting step (`id: post_review`) comments the review on the PR, or a "review did not produce output" fallback if the file is empty.
11. **"Report result to Linear"** — `if: always() && steps.details.outcome == 'success'`, so it runs even when claim/implement/PR/checks failed, but not if the details fetch itself failed (in that case nothing was claimed, so the issues are still queued and self-heal). It first derives `REVIEW_NOTE` from `steps.post_review.outcome` — "An automated code review is posted on the PR." vs "The automated code review could not be posted — check the run log." — so the comment never over-claims a review that didn't land. Then it picks one of four bodies (see the failure-mode table); the "all good" body requires **both** an empty failed-checks list **and** `steps.checks.outcome == 'success'`, so a checks step that died mid-run reads as "checks did not pass cleanly (checks did not complete)" rather than "Checks passed". The merge instruction interpolates the real `staging_branch` name.

### Prompt-injection defenses

Linear issue text is attacker-influenceable (anyone who can file an issue can write anything), so it is handled as data, not as workflow syntax:

- **Triage never sees issue text in its prompt.** The prompt only names the *file path* `queue.json`; titles/descriptions live inside that file and are read by the agent's Read tool. Nothing user-authored is interpolated into the workflow YAML, the action's `prompt:` input, or a shell command line for triage. (Descriptions are also truncated to 600 chars there.) On the way back, triage output is fenced by the validate step — including the exactly-one-JSON-document rule, which blocks a prompt-injected agent from smuggling extra documents past a naive parser.
- **The implement prompt does embed issue text** (Claude must read the full issue), and it travels through `$GITHUB_OUTPUT` as a multi-line output. That's where the **random heredoc** comes in: the output is written as `prompt<<__CLAUDE_EOF_$(openssl rand -hex 16)__`. With a fixed delimiter (`EOF`), an issue description containing that literal line could terminate the heredoc early and then define *arbitrary additional step outputs* — a classic GitHub Actions output-injection. A 16-byte random delimiter per run makes the terminator unguessable.
- Everywhere else, user-influenced values (PR bodies, issue ids) are passed via `env:` and consumed with `printf '%s' "$VAR"`, never interpolated into `${{ }}` inside `run:` scripts.

### Anti-recursion: why commit statuses, and why each workflow is self-contained

GitHub deliberately does not let events created with a workflow's own `github.token` trigger other workflows — otherwise a workflow that pushes could trigger itself forever. Concretely for this system:

- The loop's `git push` + `gh pr create` (both under `github.token`) fire **no** `push`/`pull_request` workflows. So a project's normal `on: pull_request` CI never runs on loop PRs. Instead the loop runs the checks *inside its own run* and reports them as **commit statuses** on the PR head SHA — same red/green signal on the PR, no second workflow needed. The example `ci.yml` exists purely for human activity: manual branches, and follow-up commits a human pushes to a `claude/*` branch (personal tokens trigger workflows normally).
- **Merged-sync works** precisely because the *merge* is performed by a human with their own credentials — that `pull_request: closed` event fires normally.
- **Promote doesn't rely on any push trigger.** Its API merge to production is made with `github.token`, so an `on: push: branches: [main]` workflow wouldn't fire. That's why the Done-flipping logic lives in the same run rather than a separate push-triggered workflow. External GitHub Apps (e.g. Vercel) are not subject to this rule — they see the push via webhooks and deploy production normally.

### Team-key scoping

Every Linear read/write is anchored to the team resolved from `linear_team_key`:

- State IDs come from `teams(filter:{ key:{ eq:$k } }).states`, so they belong to that team only.
- Issue *lists* are filtered by those state IDs (`issues(filter:{ state:{ id:{ eq:… } } })`) — a state ID is team-specific, so this never matches issues from other teams even though the query itself isn't team-filtered. This matters most in promote, which moves *everything* in Staging to Done: "everything" means everything in *this team's* Staging state.
- Individual lookups use `issue(id: "ABC-12")` — Linear resolves human identifiers directly, and the identifier's prefix is the team key.

Net effect: multiple teams/projects in one workspace are safe; two repos can even run loops against two different teams with the same API key.

## `linear-merged-sync.yml`

Single job `sync` (timeout 10 min), single step:

- Extracts the marker from the PR body with `grep -oE '<!-- linear-issues: [A-Z][A-Z0-9]*-[0-9]+(,[A-Z][A-Z0-9]*-[0-9]+)* -->'`, first match only (`head -1`). **No marker → exit 0**: it's a human PR, nothing to sync. The marker is the *only* join key between the loop and merged-sync — there is no shared state, database, or artifact.
- Resolves the team's `Staging` state ID (hard error if missing).
- Per identifier: resolve UUID via `issue(id:)` (**warn + skip** if unresolvable), `issueUpdate` to Staging (**warn + skip** on failure), then comment with the PR number/link. The comment names the merged PR's actual base branch (`github.event.pull_request.base.ref`), not a hardcoded "staging". Per-issue failures never abort the rest of the list.

Guards the reusable workflow does **not** implement — the caller must: trigger on `pull_request: types: [closed]` with `branches: [staging]` (base-branch filter) and `if: github.event.pull_request.merged == true` (merged, not just closed). The marker regex constrains identifiers to `[A-Z][A-Z0-9]*-[0-9]+`, and the loop only writes identifiers it fetched from Linear, so a hand-crafted marker in a human PR body can at worst move that author's guessable team issues to Staging — same privilege the merger already has.

## `linear-promote.yml`

Single job `promote` (timeout 10 min), two steps:

1. **Merge** via `POST /repos/{repo}/merges` (`base=production`, `head=staging`) with `gh api`. Three outcomes: non-zero exit whose response mentions "conflict" → hard error telling the operator to resolve manually (PR from staging into production) and re-run; other non-zero → hard error with the raw response; empty response body → production already contains staging ("nothing to merge", still proceeds to step 2 — so re-running Promote after a manual conflict resolution still flips the Linear issues).
2. **Flip issues:** resolve `Staging` and `Done` state IDs (hard error if either is missing — normally caught much earlier, since the loop's triage validates all four statuses on every run), list up to `first:50` issues in Staging, and for each: `issueUpdate` to Done (**warn + skip** on failure) + a "promoted to production" comment with the run link.

## Failure modes

| Outcome | Issue state afterwards | Linear comment |
|---|---|---|
| Queue empty (idle run) | — | none |
| Team key wrong / any of the four statuses missing | stays **Claude Queue** | none (triage errors before anything is claimed) |
| Triage agent fails or emits malformed JSON | proceeds as singletons | claim comments as usual; only difference is no grouping |
| More groups than `max_groups` | overflow stays **Claude Queue** | none for overflow; picked up next run |
| Leg dies before its claim (checkout / details fetch fails, runner lost) | stays **Claude Queue** | none — next hourly run retries automatically; other legs unaffected |
| Claim mutation fails mid-group | claimed issues of that group **In Progress**, rest **Claude Queue** | claim comments on the claimed ones, then the "run failed" report to the whole group — it tells each state how to recover (In Progress → drag back; Claude Queue → auto-retried). Other groups unaffected. |
| Implement/PR step errors (after claim) | **In Progress** | "The automation run failed… If it shows In Progress, move it back to Claude Queue to retry; if it is still in Claude Queue, the next hourly run retries it automatically." |
| Claude makes no changes (no commits vs base) | **In Progress** | "made no code changes… move it back to Claude Queue to retry… or close it." No PR. |
| PR opened, checks fail or the checks step dies | **In Progress** | PR link + "checks did not pass cleanly (\<names, or 'checks did not complete'\>)" + review note; "fix on the branch, or close the PR and move this back to Claude Queue." |
| PR opened, checks pass | **In Progress** | PR link, "Checks passed." + whether the automated review was posted or could not be posted (`REVIEW_NOTE`); merge target names the real staging branch. |
| Human merges loop PR | **Staging** | "Merged into \<base branch\> via PR #N…" |
| Human merges own PR (no marker) | untouched | none |
| Merged-sync can't resolve/move one issue | that issue stays **In Progress** | none for it; others proceed (warn + skip) |
| Promote succeeds | all team **Staging** issues → **Done** | "Promoted to production…" |
| Promote merge conflict | stays **Staging** | none (run errors with manual-resolution instructions) |

Common thread: **claimed issues are never automatically requeued.** Every post-claim failure is left where a human will see it (In Progress with a comment, a red run, an open PR with red statuses), and the recovery action is always the same drag back to Claude Queue. Pre-claim failures need no human at all — the issues never left the queue, so the next cron retries them.
