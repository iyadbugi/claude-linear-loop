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
2. **The PR body marker** `<!-- linear-issues: ABC-1 -->`, written by the loop and parsed by merged-sync. The loop now writes exactly one identifier (one PR per issue); merged-sync's regex still accepts the historical comma-separated form.

## `linear-loop.yml`

Two jobs: `triage` (timeout 20 min) and `implement` (timeout 45 min, matrix fan-out, `needs: triage`). The first job is still **named** `triage` in the YAML — a holdover from v1 — but it no longer groups anything: it fetches the queue, classifies each issue UI/non-UI, and builds a one-entry-per-issue matrix.

### Job `triage`

**Step "Fetch queued issues (team-scoped)"** — pure bash/curl/jq, no Claude.

- Resolves the team via `teams(filter:{ key:{ eq:$k } })` including its `states { id name type }`. Hard error if no team matches the key.
- Resolves state IDs by exact name for **all four** statuses: `Claude Queue`, `In Progress`, `Staging`, and `Done`. Hard error listing every missing one. `Done` is only *used* by `linear-promote.yml`, but it's validated here so a misconfigured team fails on the first loop run rather than on the first promotion.
- Fetches queued issues: `issues(filter:{ state:{ id:{ eq:$queueStateId } } }, first:50, orderBy:createdAt)`. Linear returns newest-first, so the node list is `reverse`d when writing `queue.json` — processing is **FIFO, oldest queued issue first**. At most 50 issues enter a run; the rest wait.
- `count == 0` → `has_issues=false`, job exits green, `implement` is skipped by its `if:`. This is the "idle run" — one API call, no Claude.
- Otherwise writes `$RUNNER_TEMP/queue.json`: `{issues:[{id, identifier, title, url, description}]}` with **descriptions truncated to 600 chars** — enough for classification; the implement job re-fetches full text.

Job-level outputs are `has_issues`, `matrix`, and `in_progress_state_id` (resolved once here, consumed by every implement leg's claim step). `team_id` is *not* exposed as a job output — implement never needs it, because it re-fetches issues by human identifier via `issue(id:)`.

**Step "Checkout (working dir for the classifier)"** — `actions/checkout@v4` on `staging_branch`, gated on `has_issues == 'true'`. The classification itself reads only the temp file `queue.json` and writes `classify.json`; it never inspects repo contents. The checkout is present only because `claude-code-action` expects to run inside a git working directory — not because classification needs the code. (Minor mismatch worth knowing: the step runs but its checked-out tree is unused by the classifier.)

**Step "Classify issues as UI / non-UI"** — gated on `has_issues == 'true'`, so it runs whenever the queue is non-empty, **including a single issue**. This is the whole point of v2: in v1 the browser check only fired when 2+ issues were grouped, so a lone UI issue silently skipped Playwright. The step:

- runs `claude-code-action@v1` with `continue-on-error: true` — a failed or malformed classification must never kill the run (it degrades to all-non-UI, logged),
- is restricted to `--allowedTools Read,Write --max-turns 6` on `classify_model` (default `sonnet`; `haiku` is plenty for a binary decision — no repo checkout is needed for classification logic),
- tells Claude to *read* `queue.json` and, per issue, decide UI vs non-UI **from title + description only** — `ui = true` for visual / layout / styling / interaction / animation changes or anything where "does it look right on the page" matters; `ui = false` for copy/content, config, data, pure logic, docs, or backend; when unsure, prefer `ui = true` — then *write* `classify.json`.

### The classify JSON contract

```json
{"issues":[{"identifier":"ABC-1","ui":true},{"identifier":"ABC-2","ui":false}]}
```

- one object per queued identifier (every identifier from `queue.json`, exactly once);
- `ui`: the boolean the classifier assigns.

Written to `$RUNNER_TEMP/classify.json`. Nothing downstream trusts it blindly — the build-matrix step turns it into a robust lookup and defaults anything missing or unparseable to non-UI.

### Step "Build matrix (one entry per issue, with UI flag)" (`id: validate`)

A deterministic jq/bash step, no Claude, gated on `has_issues == 'true'`. Rules, in order:

1. **Build an identifier→ui lookup (`UIMAP`)** from `classify.json`, but only if the file is non-empty (`-s`):
   ```
   jq -c '[ .issues[]? | select(.identifier|type=="string")
            | {key: .identifier, value: ((.ui==true) or (.ui=="true"))} ] | from_entries'
   ```
   - `(.ui==true) or (.ui=="true")` accepts a JSON boolean **or** the string `"true"` (LLMs emit both); anything else is false;
   - a jq error falls back to `{}` (`2>/dev/null || echo '{}'`), and an empty result is normalized to `{}`.
2. **Degrade, don't break:** if `UIMAP` is `{}` (classifier failed, wrote nothing, or produced no usable entries), emit `::warning::UI classification unavailable or empty — defaulting all issues to non-UI this run.` The run continues; only the browser step is skipped this cycle.
3. **One matrix entry per queued issue** (`queue.json` is already FIFO):
   ```
   {name: (.identifier|ascii_downcase), issues: .identifier, ui: ($ui[.identifier] // false)}
   ```
   — `ui` is looked up by identifier, **defaulting to `false`** for any issue the classifier omitted. The list is capped with `.[0:$cap]` where `$cap` is `max_issues`.
4. **Cap with notice:** if the queue held more issues than the cap kept, emit `::notice::Capping at <max_issues> issue(s) this run; still queued for next run: <identifiers>`. Overflow issues are **never claimed**, so they stay in Claude Queue for the next run — the overflow mechanism, not an error.
5. **Branch slug = lowercased identifier.** Identifiers are globally unique, so `name: .identifier|ascii_downcase` is a collision-free branch slug on its own — none of v1's slug-derivation, index-suffixing, or cross-group de-duplication is needed anymore (all of that machinery is gone with grouping). It becomes `claude/<name>-<run_id>` in the implement job.

The result is exported as the job's `matrix` output: `{include:[{name: "abc-1", issues: "ABC-1", ui: bool}]}` — one entry per issue.

### Claiming — why it happens per-issue in `implement`, not in `triage`

There is no claim step in the first job. Each matrix leg claims **its own issue** as its second step — right after "Fetch issue details", *before* dependency install and Claude. For the issue (UUID from the just-built `issues.json`): `issueUpdate(stateId: <In Progress>)` — hard error on failure, with a hint to check the API key's write scope — plus a `commentCreate` ("Claimed by an automation run… A PR will follow shortly."). The In Progress state ID comes from the first job's output `in_progress_state_id`.

Why per-issue, per-leg:

- **Crash-safety by default.** If a leg dies *before* its claim (checkout failure, unresolvable issue in the details fetch, lost runner), the issue never left **Claude Queue** — the next hourly run simply retries it. No stranded In Progress issues, no manual un-sticking. Claiming early *within* the leg (before install/Claude, which are the slow, flaky parts) keeps the pre-claim window as small as possible while preserving this property.
- **No double-pick risk.** The caller's `concurrency: { group: linear-loop, cancel-in-progress: false }` serializes whole runs (concurrency on a *called* workflow is not applied at the caller level, hence it must live in the caller), so no other run can fetch the queue while this run's claims are still pending.
- **Per-issue blast radius.** `fail-fast: false` means a claim failure kills only that leg; other issues proceed. And because the details step has already succeeded by then, the leg's "Report result to Linear" step still fires, so the issue gets a comment telling the human how to recover in either state.
- **Claim-after-matrix still holds:** only issues in the final, capped matrix reach a leg, so overflow beyond `max_issues` is never claimed and stays queued.

The trade-off is one-directional: once claimed, any failure leaves the issue **In Progress** — recovery for a *claimed* issue is always "a human drags it back" (no auto-requeue; an hourly auto-retry of a deterministic failure would burn tokens forever). Failures *before* the claim self-heal via the next cron.

### Job `implement`

`strategy: fail-fast: false, max-parallel: 3`, one leg per issue from the matrix. Steps:

1. **Checkout** the staging branch.
2. **"Fetch issue details and build the prompt"** — re-fetches the issue's *full* description via `issue(id: $ident)`; Linear's `issue(id:)` resolves **human identifiers** like `IYA-21` directly, no UUID lookup needed. Builds `issues.json` (id/identifier/title/url — used by the claim, PR, and report steps) and `issues.md` (the markdown fed to Claude). PR title: `"ABC-1: <title>"`, newlines flattened, truncated to 120 chars with `jq -Rr '.[0:120]'` — jq slices by codepoint, whereas GNU `cut -c` is byte-based and can garble UTF-8 titles. (The step still splits `matrix.issues` on commas via a `for` loop — harmless, since the matrix now feeds exactly one identifier per leg.) The whole prompt is emitted to `$GITHUB_OUTPUT` behind a random heredoc delimiter — see Prompt-injection defenses.
3. **"Claim issues (move to In Progress)"** — see the section above.
4. **Node 22 + `install_command`.**
5. **UI-only steps** (`if: matrix.ui`): install the Playwright Chromium build **matching the pinned MCP server** — `npm view "@playwright/mcp@<playwright_mcp_version>" dependencies.playwright` resolves the MCP package's own playwright dependency, and `npx -y playwright@<that version> install --with-deps chromium` installs the corresponding browser revision (mismatched revisions fail at runtime with "Executable doesn't exist"). Then `mkdir -p "$RUNNER_TEMP/pw-out"` (the screenshot output dir) and start `dev_server_command` under `nohup`, polling `dev_server_port` up to 120 s (60 × 2 s), failing the leg (with the last 50 log lines) if it never comes up.
6. **"Compose Claude args":** base tools `Edit,Read,Write,Bash,Glob,Grep`; UI legs add `mcp__playwright` and an `--mcp-config` launching `@playwright/mcp@<playwright_mcp_version>` (the same pinned version as step 5 — never `@latest`) with `--headless --isolated --output-dir <RUNNER_TEMP>/pw-out`. The `--output-dir` is what makes Playwright's screenshots land where the next step can upload them.
7. **"Implement with Claude"** — the prompt forbids all git operations (a later step owns them), mandates TDD ("first write or extend a test that fails, then implement until it passes"), requires running the `check_commands` before finishing, and — on UI legs — requires visually confirming the change through Playwright against the local dev server **and** saving a `before.png` (affected page before the change) and `after.png` (after) via the Playwright screenshot tool, as evidence for the human reviewer. It explicitly allows making no edits when no code change is needed.
8. **"Attach UI screenshots to the run"** (`if: always() && matrix.ui`) — `actions/upload-artifact@v4` uploads `$RUNNER_TEMP/pw-out` as the artifact `ui-evidence-<name>` (`<name>` = the lowercased identifier), `retention-days: 14`, `if-no-files-found: ignore` (a leg that produced no screenshots does not fail here). `always()` so the evidence survives even if a later step fails. See "Screenshot capture and upload" below.
9. **"Open a PR with Claude's changes":** branch `claude/<name>-<run_id>` (`<name>` = the lowercased identifier), commit anything dirty as the configured git author, and — key detail — **skip the PR if `git rev-list --count origin/<staging>..HEAD` is 0** (Claude made no change ⇒ `pr_url` output is empty, and every later step is gated on `pr_url != ''`). Otherwise push and `gh pr create` with a body containing the issue link, the run link, human instructions, and the machine marker (see below); on UI legs the body also links to the `ui-evidence-<name>` artifact.
10. **"Run checks and report as commit statuses":** for each non-blank line of `check_commands`, sets a `pending` commit status on the PR head SHA, runs the command with `bash -e`, then flips it to `success`/`failure`. Status context = `linear-loop/<name>` where `<name>` is the command's **last whitespace-separated token** stripped to `[a-zA-Z0-9_-]` (`npm run lint` → `linear-loop/lint`), falling back to `check-<i>`. Duplicate names are uniquified with a `-<command index>` suffix (tracked in a `SEEN` list), so two commands ending in the same word still get distinct statuses. **A failing check does not fail the job** (`set -uo pipefail`, no `-e` around the loop); the PR stays open with red statuses for a human to judge.
11. **Review:** `gh pr diff` into `pr.diff` (`id: diffprep`, `continue-on-error: true` — a transient `gh` failure must not kill the leg). The Claude review step runs only if diffprep succeeded, itself `continue-on-error` (tools `Read,Glob,Grep,Write`, 12 turns, `review_model`), and writes `review.md` with fixed sections (Summary / Correctness concerns / Test coverage & TDD compliance / Verdict, where Verdict ∈ "Looks safe to merge" / "Merge with caution" / "Needs changes"). The posting step (`id: post_review`) comments the review on the PR, or a "review did not produce output" fallback if the file is empty.
12. **"Report result to Linear"** — `if: always() && steps.details.outcome == 'success'`, so it runs even when claim/implement/PR/checks failed, but not if the details fetch itself failed (in that case nothing was claimed, so the issue is still queued and self-heals). It first derives `REVIEW_NOTE` from `steps.post_review.outcome` — "An automated code review is posted on the PR." vs "The automated code review could not be posted — check the run log." — so the comment never over-claims a review that didn't land. Then it picks one of four bodies (see the failure-mode table); the "all good" body requires **both** an empty failed-checks list **and** `steps.checks.outcome == 'success'`, so a checks step that died mid-run reads as "checks did not pass cleanly (checks did not complete)" rather than "Checks passed". The merge instruction interpolates the real `staging_branch` name.

### Screenshot capture and upload

Only UI legs (`matrix.ui == true`) produce screenshots; the path is:

1. **Output dir.** The "Start dev server" step does `mkdir -p "$RUNNER_TEMP/pw-out"`, and "Compose Claude args" points the Playwright MCP at it with `--output-dir "$RUNNER_TEMP/pw-out"`. Everything the Playwright screenshot tool writes lands there.
2. **Capture.** The implement prompt instructs Claude to screenshot the affected page as `before.png` *before* editing and `after.png` *after* — the MCP writes both into `pw-out`.
3. **Upload.** "Attach UI screenshots to the run" (`if: always() && matrix.ui`) uploads `pw-out` as the workflow artifact `ui-evidence-<identifier>` (lowercased identifier), `retention-days: 14`, `if-no-files-found: ignore`. `always()` means the artifact is captured even if implement, checks, or review later fail.
4. **Link.** The PR body adds a line pointing at the `ui-evidence-<identifier>` artifact on the loop run.

**These are run artifacts you download, not inline PR images.** GitHub's REST API cannot attach images inline to issue/PR comments (it only renders Markdown that references an already-hosted image URL), so there is no reliable way to embed the before/after pair *in* the PR conversation. The workflow artifact is the reliable mechanism: open the loop run, download `ui-evidence-<identifier>`, unzip, and compare `before.png` / `after.png`. Do not expect thumbnails in the PR.

### Prompt-injection defenses

Linear issue text is attacker-influenceable (anyone who can file an issue can write anything), so it is handled as data, not as workflow syntax:

- **Classify never sees issue text in its prompt.** The classify prompt only names the *file path* `queue.json`; titles/descriptions live inside that file and are read by the agent's Read tool. Nothing user-authored is interpolated into the workflow YAML, the action's `prompt:` input, or a shell command line for the classifier. (Descriptions are also truncated to 600 chars there.) On the way back, `classify.json` is never trusted structurally — the build-matrix step only ever *looks up* a `ui` boolean by identifier and defaults everything else to false. So a prompt-injected classifier can at most mislabel an issue's UI flag (worst case: a browser check that should have run is skipped, or one runs needlessly); it cannot inject issues, change identifiers, or alter control flow.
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
| Classifier fails or emits malformed JSON | all issues treated as **non-UI** this run (logged `::warning::`) | none special — each issue still gets its normal PR and comment, just no browser check that run |
| More than `max_issues` queued | overflow stays **Claude Queue** | none for overflow; picked up next run |
| Leg dies before its claim (checkout / details fetch fails, runner lost) | stays **Claude Queue** | none — next hourly run retries automatically; other legs unaffected |
| Claim mutation fails for an issue (`issueUpdate` error) | stays **Claude Queue** (the update never took, so the leg errors out) | the "run failed" report fires and tells the human how to recover in either state; since the issue is still queued, the next hourly run retries it. Each issue's leg is independent (`fail-fast: false`), so other issues proceed. |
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
