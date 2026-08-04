# Architecture

Internals of the two reusable workflows, for maintainers. The user-facing walkthrough is in the [README](../README.md). File references below are to `.github/workflows/` in this repo.

## Big picture

```
linear-loop.yml        Claude Queue → In Progress, opens PRs into trunk
linear-merged-sync.yml In Progress  → Done, on human merge of a loop PR into trunk
```

This is a trunk model: the loop opens PRs directly into the repo's single long-lived trunk/default branch (default `main`), and merging one ships the change — the issue goes straight to **Done**. There is no separate staging branch and no promote step.

The two workflows never talk to each other directly. They are joined by two shared contracts:

1. **Linear statuses by exact name**, scoped to one team (`Claude Queue`, `In Progress`, `Done`).
2. **The PR body marker** `<!-- linear-issues: ABC-1 -->`, written by the loop and parsed by merged-sync. The loop now writes exactly one identifier (one PR per issue); merged-sync's regex still accepts the historical comma-separated form.

## `linear-loop.yml`

Two jobs: `triage` (timeout 20 min) and `implement` (timeout 45 min, matrix fan-out, `needs: triage`). The first job is still **named** `triage` in the YAML — a holdover from v1 — but it no longer groups anything: it fetches the queue and builds a one-entry-per-issue matrix.

### Job `triage`

**Step "Fetch queued issues (team-scoped)"** — pure bash/curl/jq, no Claude.

- Resolves the team via `teams(filter:{ key:{ eq:$k } })` including its `states { id name type }`. Hard error if no team matches the key.
- Resolves state IDs by exact name for **all three** statuses: `Claude Queue`, `In Progress`, and `Done`. Hard error listing every missing one. `Done` is only *used* by `linear-merged-sync.yml`, but it's validated here so a misconfigured team fails on the first loop run rather than on the first merge.
- Fetches queued issues: `issues(filter:{ state:{ id:{ eq:$queueStateId } } }, first:50, orderBy:createdAt)`. Linear returns newest-first, so the node list is `reverse`d when writing `queue.json` — processing is **FIFO, oldest queued issue first**. At most 50 issues enter a run; the rest wait.
- `count == 0` → `has_issues=false`, job exits green, `implement` is skipped by its `if:`. This is the "idle run" — one API call, no Claude.
- Otherwise writes `$RUNNER_TEMP/queue.json`: `{issues:[{id, identifier, title, url, description}]}` with **descriptions truncated to 600 chars** — enough to build the matrix; the implement job re-fetches full text.

Job-level outputs are `has_issues`, `matrix`, and `in_progress_state_id` (resolved once here, consumed by every implement leg's claim step). `team_id` is *not* exposed as a job output — implement never needs it, because it re-fetches issues by human identifier via `issue(id:)`.

### Step "Build matrix (one entry per issue)" (`id: validate`)

A deterministic jq/bash step, no Claude, gated on `has_issues == 'true'`. Rules, in order:

1. **One matrix entry per queued issue** (`queue.json` is already FIFO):
   ```
   {name: (.identifier|ascii_downcase), issues: .identifier}
   ```
   The list is capped with `.[0:$cap]` where `$cap` is `max_issues`.
2. **Cap with notice:** if the queue held more issues than the cap kept, emit `::notice::Capping at <max_issues> issue(s) this run; still queued for next run: <identifiers>`. Overflow issues are **never claimed**, so they stay in Claude Queue for the next run — the overflow mechanism, not an error.
3. **Branch slug = lowercased identifier.** Identifiers are globally unique, so `name: .identifier|ascii_downcase` is a collision-free branch slug on its own — none of v1's slug-derivation, index-suffixing, or cross-group de-duplication is needed anymore (all of that machinery is gone with grouping). It becomes `claude/<name>-<run_id>` in the implement job.

The result is exported as the job's `matrix` output: `{include:[{name: "abc-1", issues: "ABC-1"}]}` — one entry per issue.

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

1. **Checkout** the trunk branch (`target_branch`).
2. **"Fetch issue details and build the prompt"** — re-fetches the issue's *full* description via `issue(id: $ident)`; Linear's `issue(id:)` resolves **human identifiers** like `IYA-21` directly, no UUID lookup needed. Builds `issues.json` (id/identifier/title/url — used by the claim, PR, and report steps) and `issues.md` (the markdown fed to Claude). PR title: `"ABC-1: <title>"`, newlines flattened, truncated to 120 chars with `jq -Rr '.[0:120]'` — jq slices by codepoint, whereas GNU `cut -c` is byte-based and can garble UTF-8 titles. (The step still splits `matrix.issues` on commas via a `for` loop — harmless, since the matrix now feeds exactly one identifier per leg.) The whole prompt is emitted to `$GITHUB_OUTPUT` behind a random heredoc delimiter — see Prompt-injection defenses.
3. **"Claim issues (move to In Progress)"** — see the section above.
4. **Node 22 + `install_command`.**
5. **"Compose Claude args":** tools `Edit,Read,Write,Bash,Glob,Grep`.
6. **"Implement with Claude"** — the prompt forbids all git operations (a later step owns them), mandates TDD ("first write or extend a test that fails, then implement until it passes"), and requires running the `check_commands` before finishing. It explicitly allows making no edits when no code change is needed. The loop does not run a browser — visual/UI changes are left for the human to verify on the PR preview.
7. **"Open a PR with Claude's changes":** branch `claude/<name>-<run_id>` (`<name>` = the lowercased identifier), commit anything dirty as the configured git author, and — key detail — **skip the PR if `git rev-list --count origin/<trunk>..HEAD` is 0** (Claude made no change ⇒ `pr_url` output is empty, and every later step is gated on `pr_url != ''`). Otherwise push and `gh pr create` with a body containing the issue link, the run link, human instructions, and the machine marker (see below).
8. **"Run checks and report as commit statuses":** for each non-blank line of `check_commands`, sets a `pending` commit status on the PR head SHA, runs the command with `bash -e`, then flips it to `success`/`failure`. Status context = `linear-loop/<name>` where `<name>` is the command's **last whitespace-separated token** stripped to `[a-zA-Z0-9_-]` (`npm run lint` → `linear-loop/lint`), falling back to `check-<i>`. Duplicate names are uniquified with a `-<command index>` suffix (tracked in a `SEEN` list), so two commands ending in the same word still get distinct statuses. **A failing check does not fail the job** (`set -uo pipefail`, no `-e` around the loop); the PR stays open with red statuses for a human to judge.
9. **Review:** `gh pr diff` into `pr.diff` (`id: diffprep`, `continue-on-error: true` — a transient `gh` failure must not kill the leg). The Claude review step runs only if diffprep succeeded, itself `continue-on-error` (tools `Read,Glob,Grep,Write`, 12 turns, `review_model`), and writes `review.md` with fixed sections (Summary / Correctness concerns / Test coverage & TDD compliance / Verdict, where Verdict ∈ "Looks safe to merge" / "Merge with caution" / "Needs changes"). The posting step (`id: post_review`) comments the review on the PR, or a "review did not produce output" fallback if the file is empty.
10. **"Report result to Linear"** — `if: always() && steps.details.outcome == 'success'`, so it runs even when claim/implement/PR/checks failed, but not if the details fetch itself failed (in that case nothing was claimed, so the issue is still queued and self-heals). It first derives `REVIEW_NOTE` from `steps.post_review.outcome` — "An automated code review is posted on the PR." vs "The automated code review could not be posted — check the run log." — so the comment never over-claims a review that didn't land. Then it picks one of four bodies (see the failure-mode table); the "all good" body requires **both** an empty failed-checks list **and** `steps.checks.outcome == 'success'`, so a checks step that died mid-run reads as "checks did not pass cleanly (checks did not complete)" rather than "Checks passed". The merge instruction interpolates the real `target_branch` name.

### UI verification is a human step

The loop does not run a browser, dev server, or Playwright, and produces no screenshots. Any visual/layout/styling/interaction change is verified by the human reviewer on the PR's preview deploy (e.g. a Vercel preview) before merging — the same review surface used for any other PR.

### Prompt-injection defenses

Linear issue text is attacker-influenceable (anyone who can file an issue can write anything), so it is handled as data, not as workflow syntax:

- **The build-matrix step never trusts issue text structurally.** It only ever reads identifiers from `queue.json` and emits one matrix entry per identifier; nothing user-authored is interpolated into the workflow YAML or a shell command line there. So a malicious issue description cannot inject issues, change identifiers, or alter control flow.
- **The implement prompt does embed issue text** (Claude must read the full issue), and it travels through `$GITHUB_OUTPUT` as a multi-line output. That's where the **random heredoc** comes in: the output is written as `prompt<<__CLAUDE_EOF_$(openssl rand -hex 16)__`. With a fixed delimiter (`EOF`), an issue description containing that literal line could terminate the heredoc early and then define *arbitrary additional step outputs* — a classic GitHub Actions output-injection. A 16-byte random delimiter per run makes the terminator unguessable.
- Everywhere else, user-influenced values (PR bodies, issue ids) are passed via `env:` and consumed with `printf '%s' "$VAR"`, never interpolated into `${{ }}` inside `run:` scripts.

### Anti-recursion: why commit statuses, and why each workflow is self-contained

GitHub deliberately does not let events created with a workflow's own `github.token` trigger other workflows — otherwise a workflow that pushes could trigger itself forever. Concretely for this system:

- The loop's `git push` + `gh pr create` (both under `github.token`) fire **no** `push`/`pull_request` workflows. So a project's normal `on: pull_request` CI never runs on loop PRs. Instead the loop runs the checks *inside its own run* and reports them as **commit statuses** on the PR head SHA — same red/green signal on the PR, no second workflow needed. The example `ci.yml` exists purely for human activity: manual branches, and follow-up commits a human pushes to a `claude/*` branch (personal tokens trigger workflows normally).
- **Merged-sync works** precisely because the *merge* is performed by a human with their own credentials — that `pull_request: closed` event fires normally, which is what moves the issue to **Done**.
- **Production deploys aren't a workflow at all.** Merging a loop PR into trunk is a human action, and external GitHub Apps (e.g. Vercel) are not subject to the anti-recursion rule anyway — they see the push to trunk via webhooks and deploy production normally. No push-triggered workflow of our own is involved in going live.

### Team-key scoping

Every Linear read/write is anchored to the team resolved from `linear_team_key`:

- State IDs come from `teams(filter:{ key:{ eq:$k } }).states`, so they belong to that team only.
- Issue *lists* are filtered by those state IDs (`issues(filter:{ state:{ id:{ eq:… } } })`) — a state ID is team-specific, so this never matches issues from other teams even though the query itself isn't team-filtered. This matters most in the loop's queue fetch, which lists *everything* in Claude Queue: "everything" means everything in *this team's* Claude Queue state.
- Individual lookups use `issue(id: "ABC-12")` — Linear resolves human identifiers directly, and the identifier's prefix is the team key.

Net effect: multiple teams/projects in one workspace are safe; two repos can even run loops against two different teams with the same API key.

## `linear-merged-sync.yml`

Single job `sync` (timeout 10 min), single step:

- Extracts the marker from the PR body with `grep -oE '<!-- linear-issues: [A-Z][A-Z0-9]*-[0-9]+(,[A-Z][A-Z0-9]*-[0-9]+)* -->'`, first match only (`head -1`). **No marker → exit 0**: it's a human PR, nothing to sync. The marker is the *only* join key between the loop and merged-sync — there is no shared state, database, or artifact.
- Resolves the team's `Done` state ID (hard error if missing).
- Per identifier: resolve UUID via `issue(id:)` (**warn + skip** if unresolvable), `issueUpdate` to Done (**warn + skip** on failure), then comment with the PR number/link. The comment names the merged PR's actual base branch (`github.event.pull_request.base.ref`), not a hardcoded name. Per-issue failures never abort the rest of the list.

Guards the reusable workflow does **not** implement — the caller must: trigger on `pull_request: types: [closed]` with `branches: [main]` (trunk base-branch filter) and `if: github.event.pull_request.merged == true` (merged, not just closed). The marker regex constrains identifiers to `[A-Z][A-Z0-9]*-[0-9]+`, and the loop only writes identifiers it fetched from Linear, so a hand-crafted marker in a human PR body can at worst move that author's guessable team issues to Done — same privilege the merger already has.

## Failure modes

| Outcome | Issue state afterwards | Linear comment |
|---|---|---|
| Queue empty (idle run) | — | none |
| Team key wrong / any of the three statuses missing | stays **Claude Queue** | none (triage errors before anything is claimed) |
| More than `max_issues` queued | overflow stays **Claude Queue** | none for overflow; picked up next run |
| Leg dies before its claim (checkout / details fetch fails, runner lost) | stays **Claude Queue** | none — next hourly run retries automatically; other legs unaffected |
| Claim mutation fails for an issue (`issueUpdate` error) | stays **Claude Queue** (the update never took, so the leg errors out) | the "run failed" report fires and tells the human how to recover in either state; since the issue is still queued, the next hourly run retries it. Each issue's leg is independent (`fail-fast: false`), so other issues proceed. |
| Implement/PR step errors (after claim) | **In Progress** | "The automation run failed… If it shows In Progress, move it back to Claude Queue to retry; if it is still in Claude Queue, the next hourly run retries it automatically." |
| Claude makes no changes (no commits vs base) | **In Progress** | "made no code changes… move it back to Claude Queue to retry… or close it." No PR. |
| PR opened, checks fail or the checks step dies | **In Progress** | PR link + "checks did not pass cleanly (\<names, or 'checks did not complete'\>)" + review note; "fix on the branch, or close the PR and move this back to Claude Queue." |
| PR opened, checks pass | **In Progress** | PR link, "Checks passed." + whether the automated review was posted or could not be posted (`REVIEW_NOTE`); merge target names the real trunk branch. |
| Human merges loop PR into trunk | **Done** | "Merged into \<base branch\> via PR #N — this change is live…" |
| Human merges own PR (no marker) | untouched | none |
| Merged-sync can't resolve/move one issue | that issue stays **In Progress** | none for it; others proceed (warn + skip) |

Common thread: **claimed issues are never automatically requeued.** Every post-claim failure is left where a human will see it (In Progress with a comment, a red run, an open PR with red statuses), and the recovery action is always the same drag back to Claude Queue. Pre-claim failures need no human at all — the issues never left the queue, so the next cron retries them.
