# claude-linear-loop

Reusable GitHub Actions workflows that turn a Linear board into a "Linear → Claude Code → GitHub PR" automation loop. You drag an issue into a **Claude Queue** status in Linear; an hourly workflow picks up everything in the queue and has Claude Code implement each issue on its own branch — one pull request per issue against your trunk branch. The PR body leads with Claude's own change summary; checks (lint / typecheck / test) run inside the loop and land on the PR as `linear-loop/*` commit statuses, and a **loop report** comment carries the check results plus an automated Claude code review. Once its PR is open, the issue moves to **In Review** — the board shows a human's input is what's missing. A human always reviews and merges — PRs are **never** auto-merged, and any visual/UI change is checked by the human on the PR's preview deploy (e.g. Vercel) before merging. Merging the PR into trunk ships the change and moves the Linear issue to **Done**. Linear stays the single source of truth for where each piece of work is.

```
 LINEAR                          GITHUB ACTIONS
 ──────                          ──────────────
┌──────────────┐   hourly cron   ┌─────────────────────────────────────┐
│ Claude Queue │────────────────▶│ fetch queue · cap at max_issues     │
└──────────────┘                 │                                     │
        ▲                        └──────────────────┬──────────────────┘
        │ retry = drag the                          │ per issue: claim it
        │ issue back here                           │ (→ In Progress), then one
        │ (fails before the claim?                  │ branch + PR into trunk
        │  auto-retried next hour)                  │
        │                                           ▼
┌──────────────┐                 ┌─────────────────────────────────────┐
│ In Progress  │◀── comment ─────│ PR opened (body = change summary) · │
└──────┬───────┘   with PR link  │ checks as linear-loop/* statuses ·  │
       │                         │ loop report (checks + code review)  │
       ▼                         └──────────────────┬──────────────────┘
┌──────────────┐    PR is open,                     │
│  In Review   │◀── a human's turn ─────────────────┤
└──────┬───────┘                                    ▼
       │                          human reviews the PR (incl. UI on the
       │                          preview deploy) & merges into trunk
       │                          (never auto-merged)
       ▼                                            │
┌──────────────┐                                    │
│     Done     │◀── merged-sync ────────────────────┘
└──────────────┘    change is live (production
                    deploys from trunk on merge)
```

## Quick start (automated setup)

This repo ships a Claude Code skill that does the entire setup for you: it detects your config, creates the Linear statuses, sets the GitHub secrets, writes the workflow files, commits them, and smoke-tests the result. Install it once:

```bash
curl -fsSL --create-dirs \
  -o ~/.claude/skills/linear-loop-setup/SKILL.md \
  https://raw.githubusercontent.com/iyadbugi/claude-linear-loop/v5/skills/linear-loop-setup/SKILL.md
```

Then start Claude Code **from inside the repo you want the loop to run on** and invoke it:

```
/linear-loop-setup
```

**Have these ready** — the run pauses for each, so it's worth having them in hand:

- Your **Linear team key** — the `ABC` in `ABC-123`. The only thing the skill can't infer.
- Permission to mint a **write-scoped Linear API key** (Linear → Settings → Security & access → Personal API keys). The loop moves issues and posts comments, so read-only won't do.
- A **Claude subscription**, for `claude setup-token`.
- `gh` installed and authenticated (`gh auth status`), and about ten minutes.

The run pauses twice for things no agent can do for you: installing the [Claude GitHub App](https://github.com/apps/claude) on the repo (easiest via `/install-github-app`, which also sets `CLAUDE_CODE_OAUTH_TOKEN`), and pasting the two secrets. Expect to run a couple of commands yourself, too — writing repo secrets and repo settings is routinely refused by Claude Code's permission classifier, so the skill hands those back to you prefixed with `!`.

Installing to `~/.claude/skills/` keeps this one-time setup skill out of your product repo. To check it in for teammates instead, put the same file at `.claude/skills/linear-loop-setup/SKILL.md` inside the repo. The URL is pinned to `v5`, the same major tag the workflows use — re-running the curl picks up fixes to both together.

Want to do it by hand, or see what the skill is doing? Steps 1–4 below are the full manual walkthrough.

## How it works

Two reusable workflows live in this repo. Your project calls them from thin caller workflows (copied from [`examples/`](examples/)):

- **`.github/workflows/linear-loop.yml` — "Linear Loop".** The hourly poller. Fetches every issue in the team's **Claude Queue** status (up to 50 per run, oldest first) and builds a one-entry-per-issue matrix (capped at `max_issues`). Then it fans out one job per issue: the job claims the issue (→ **In Progress**, with a Linear comment), Claude implements the change on a fresh `claude/<identifier>-<run-id>` branch, opens a PR into the trunk branch (body led by Claude's change summary) and moves the issue to **In Review**, runs your check commands (reported as `linear-loop/*` commit statuses on the PR head SHA), and posts a **loop report** comment — a check-results table plus an automated code review. Any visual/UI change is verified by the human on the PR's preview deploy before merging — the loop does not run a browser. Every issue gets a Linear comment with the outcome.
- **`.github/workflows/linear-merged-sync.yml` — "Linear Merged Sync".** Fires when a human merges a PR into the trunk branch. It reads the `<!-- linear-issues: ... -->` marker the loop put in the PR body and moves each named issue from **In Review** to **Done** with a comment — the change is now live. PRs without the marker (your own hand-made PRs) are ignored.

## Prerequisites

- A **Linear** workspace with a team. You need the team key (the `ABC` in `ABC-123`). All lookups are scoped to that team, so other teams and projects in the workspace are unaffected.
- A **GitHub repo** with one long-lived trunk branch that is the repo's **default** branch (e.g. `main`). Crons only fire from the default branch, so that's the branch the loop works on and opens PRs into.
- A **Claude subscription** (for `claude setup-token`) and the [Claude Code CLI](https://claude.com/claude-code) installed locally once, to generate the token.
- Optional: **Vercel** (or similar). With Vercel, preview deploys build for PRs, and production deploys from trunk on merge. The loop is deploy-provider-agnostic — it only manages git and Linear.

## Step 1 — Linear setup

**Create the four statuses.** In Linear: **Settings → your Team → Issue statuses & automations**. The loop needs these exact names with these exact category types:

| Status name | Type (category) | Used for |
|---|---|---|
| `Claude Queue` | unstarted | drag issues here to hand them to the loop |
| `In Progress` | started | set automatically when the loop claims an issue |
| `In Review` | started | set automatically once the issue's PR is open — a human's turn |
| `Done` | completed | set automatically when you merge the loop's PR |

Names must match exactly (including the space in "Claude Queue"). The loop validates all four up front on every run and fails fast with an error naming every missing status, so misconfiguration surfaces on the first run. (Upgrading from a pre-v5 two-tier setup that still has a `Staging` status? Rename it to `In Review` — history is kept, and the loop looks statuses up by name only.)

**Create a personal API key** with **write** access (the loop updates issue statuses and posts comments): Linear **Settings → Security & access → Personal API keys → New API key**. Keep it for Step 2.

## Step 2 — GitHub setup

1. **Install the Claude Code GitHub App** on the repo: <https://github.com/apps/claude>, or run `/install-github-app` in Claude Code, which installs it *and* sets `CLAUDE_CODE_OAUTH_TOKEN` for you. The `claude-code-action` steps need it.

   If you use `/install-github-app`, it also opens a PR adding `claude.yml` and `claude-code-review.yml`. Keep `claude.yml` (`@claude` mentions — no overlap with the loop); **delete `claude-code-review.yml`** unless you want it. It triggers on `pull_request`, so every loop PR gets a permanent "1 workflow awaiting approval" banner *and* a second Claude review duplicating the loop's own. An `if:` guard skips the review but not the banner — the approval gate is evaluated before `if:`.
2. **Allow Actions to create PRs.** Repo **Settings → Actions → General**, then scroll to **Workflow permissions** at the bottom of the page (not the *Fork pull request workflows* section above it): select **Read and write permissions** and tick **"Allow GitHub Actions to create and approve pull requests"**, then **Save**. Without this the loop writes and pushes a branch, then fails at the last step with `GitHub Actions is not permitted to create or approve pull requests` — after a full paid Claude run. Or by CLI:

   ```bash
   gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow --input - <<'JSON'
   {"default_workflow_permissions":"write","can_approve_pull_request_reviews":true}
   JSON
   ```

   Verify it stuck — the radio and the checkbox save independently, and the checkbox not saving is a common failure:

   ```bash
   gh api repos/{owner}/{repo}/actions/permissions/workflow -q .can_approve_pull_request_reviews   # must be: true
   ```
3. **Add the two secrets** (repo **Settings → Secrets and variables → Actions**, or via CLI):

   ```bash
   gh secret set LINEAR_API_KEY            # paste the Linear key from Step 1
   claude setup-token                       # run locally; requires a Claude subscription
   gh secret set CLAUDE_CODE_OAUTH_TOKEN    # paste the token it prints — skip if /install-github-app set it
   ```

4. **Make the trunk branch the default branch.** Scheduled crons only fire from the default branch, so the hourly loop dies silently otherwise. If your trunk is already the default (e.g. `main`), you're done.

   ```bash
   gh repo edit --default-branch main
   ```

## Step 3 — Install the workflows

Copy the three files from this repo's `examples/` directory into your project:

| Copy from | To (in your repo) |
|---|---|
| `examples/linear-loop.caller.yml` | `.github/workflows/linear-loop.yml` |
| `examples/linear-merged-sync.caller.yml` | `.github/workflows/linear-merged-sync.yml` |
| `examples/ci.yml` | `.github/workflows/ci.yml` |

Then edit the marked inputs:

- In both callers: `linear_team_key` (replace `ABC`).
- In `linear-loop.yml`: `git_user_name` and `git_user_email`. **The email must belong to a real GitHub account** — Vercel refuses to build PR previews for commits from unknown authors (see Troubleshooting). Set `target_branch` if your trunk isn't `main`.
- If your project isn't plain npm: `install_command`, `check_commands`.
- In `linear-merged-sync.yml`: the `pull_request` trigger's `branches:` filter must name your trunk branch (`main`), so the sync only fires on merges into trunk.
- `ci.yml` is a plain (non-reusable) CI workflow for *human* pushes — adapt its steps to your stack, and keep them in sync with your `check_commands`. It triggers on `push` only, **deliberately not** `pull_request`: bot-opened PRs would queue a `pull_request` run stuck behind a "workflow awaiting approval" prompt (see Troubleshooting), while `push` runs are never created for the loop's own pushes and fire normally for yours. The loop's PRs get their checks from the loop itself, as `linear-loop/*` statuses.

Keep the `concurrency` and `permissions` blocks from `linear-loop.caller.yml` as-is — a called workflow's own concurrency/permissions are not applied at the caller level, so they must live in your caller.

Commit everything to the **default (trunk) branch** — workflows only run from there.

**Automated alternative:** the [`linear-loop-setup`](skills/linear-loop-setup/SKILL.md) skill does all of this — and Steps 1, 2 and 4 — for you. See [Quick start](#quick-start-automated-setup).

## Step 4 — First run

1. With the Linear queue still **empty**, trigger the loop manually: Actions tab → **Linear Loop** → Run workflow, or:

   ```bash
   gh workflow run "Linear Loop"
   ```

   Expect a green run within seconds: the triage job logs `No issues in Claude Queue — nothing to do.` and the implement job is skipped. This proves the team key, statuses, and `LINEAR_API_KEY` are wired correctly. It proves nothing past triage, though — the App install, `CLAUDE_CODE_OAUTH_TOKEN`, and PR creation are all first exercised by step 2, so confirm Step 2's `can_approve_pull_request_reviews` reads `true` before queueing a real issue.

2. Create a trivial test issue in Linear (e.g. "Fix the typo 'teh' in the footer"), drag it to **Claude Queue**, and dispatch the loop again (or wait for the hourly cron). Watch the full cycle: claim comment + **In Progress** → PR opens into `main` with `linear-loop/*` statuses and a loop-report comment, issue moves to **In Review** → you merge → issue moves to **Done** with a comment and the change is live.

## Usage

**Day to day:** write issues in Linear as usual; when one is ready for Claude, drag it to **Claude Queue**. The cron runs hourly (top of the hour, UTC; GitHub may delay a few minutes) — or dispatch "Linear Loop" manually for an immediate run. Everything sitting in **In Review** has an open PR waiting on you. Review those PRs like any teammate's: read the change summary in the body and the loop report (checks + automated review), look at the Vercel preview if you have one, push follow-up commits to the `claude/*` branch if needed (your pushes trigger normal CI), then merge.

**What each Linear comment means:**

| Comment (abridged) | Meaning |
|---|---|
| "Claimed by an automation run… A PR will follow shortly." | The loop picked the issue up and moved it to **In Progress**. |
| "Claude opened a PR… — now **In Review**. Checks passed." | Success — go review and merge. Also says whether the automated code review was posted on the PR or could not be posted. |
| "Claude opened a PR — now **In Review** — but checks did not pass cleanly (…)." | PR is open, but some checks failed (their names are listed) or the checks step did not complete. Fix on the branch yourself, or close the PR and drag the issue back to **Claude Queue** to retry. |
| "Claude ran but made no code changes…" | Claude decided no change was needed (or couldn't find one). Left **In Progress** so it won't retry hourly; sharpen the description and re-queue, or close the issue. |
| "The automation run failed for this issue." | Something errored. If the issue shows **In Progress**, drag it back to **Claude Queue** to retry; if it is still in **Claude Queue** (the run died before claiming it), the next hourly run retries it automatically. |
| "Merged into **\<your trunk branch\>** via PR #N — this change is live (or deploying now)." | You merged into trunk; issue is now **Done**. |

**Retrying failures:** any run that fails (or makes no changes) *after* claiming an issue leaves it **In Progress** (or **In Review** if its PR got opened first) with a comment explaining why; retry by dragging the issue back to **Claude Queue**. This is deliberate: claimed issues are never auto-requeued, because that would retry the same failure every hour forever. The one exception is a leg that dies *before* its claim — that issue never left **Claude Queue**, so the next hourly run picks it up automatically.

**One PR per issue:** the loop processes each queued issue independently — one issue, one branch, one PR (no bundling). At most `max_issues` issues (default 3) are implemented per run, and overflow simply stays in **Claude Queue** for the next hour. The implementation prompt requires TDD — test-first for any testable logic — and your `check_commands` enforce it. Visual/UI changes are not verified by the loop; the human checks them on the PR's preview deploy (e.g. Vercel) before merging.

## Configuration reference

### `linear-loop.yml` (workflow_call inputs)

| Input | Type | Default | Purpose |
|---|---|---|---|
| `linear_team_key` | string | *(required)* | Linear team key (e.g. `IYA`) — all status lookups are scoped to this team |
| `target_branch` | string | `main` | Trunk branch the loop works on and opens PRs into |
| `model` | string | `sonnet` | Model for the implementation agent |
| `review_model` | string | `sonnet` | Model for the code-review agent |
| `max_issues` | number | `3` | Max issues (branches/PRs) per run; overflow stays queued for the next run |
| `max_turns` | number | `30` | Max agent turns for the implementation step |
| `install_command` | string | `npm ci` | Shell command that installs dependencies |
| `check_commands` | string | `npm run lint` ⏎ `npm run typecheck` ⏎ `npm test` | Newline-separated check commands; each becomes a `linear-loop/*` commit status on the PR |
| `git_user_name` | string | *(required)* | Commit author name for loop commits |
| `git_user_email` | string | *(required)* | Commit author email — MUST be linked to a GitHub account, or Vercel blocks PR previews |
| `show_full_output` | boolean | `false` | Show Claude's full tool activity in the run log (debugging) |

Secrets: `LINEAR_API_KEY` (required), `CLAUDE_CODE_OAUTH_TOKEN` (required).

**Verifying UI changes.** The loop does not run a browser. Any visual/layout/styling/interaction change is verified by the human reviewer on the PR's preview deploy (e.g. a Vercel preview) before merging.

### `linear-merged-sync.yml`

| Input | Type | Default | Purpose |
|---|---|---|---|
| `linear_team_key` | string | *(required)* | Linear team key |

Secrets: `LINEAR_API_KEY` (required).

## Troubleshooting / FAQ

**Why doesn't my normal CI run on the loop's PRs? / Why does `ci.yml` trigger on `push`, not `pull_request`?** Two GitHub behaviors combine here. (1) *Push anti-recursion:* pushes made with a workflow's built-in `github.token` do **not** trigger `on: push` workflows — by design, to prevent infinite loops. So the loop's branch pushes are silent, and the loop runs your `check_commands` itself, reporting each as a `linear-loop/<name>` **commit status** on the PR head SHA — equivalent signal, different plumbing. (2) *Bot-PR approval gating* (GitHub change, June 2026): PRs opened with `github.token` now **do** create `pull_request` runs — but held in an approval-required state, which would put a permanent "1 workflow awaiting approval" prompt on every loop PR. There is no repo setting to disable that. Hence `ci.yml` triggers on `push` only: loop branches produce no runs at all, while your own pushes — including follow-up commits to a `claude/*` branch — run CI normally and attach to the PR via the head SHA. Your *merge* of a loop PR fires `pull_request: closed` normally (personal token) — that's what drives merged-sync.

**The run wrote the code and pushed a branch, then failed with `GitHub Actions is not permitted to create or approve pull requests`.** The repo's **"Allow GitHub Actions to create and approve pull requests"** setting is off — Step 2.2. It's the most expensive misconfiguration here, because it only surfaces at the very end of a full implement run. Turn it on, then re-queue the issue (move it back to **Claude Queue**) and dispatch again; the retry makes a fresh branch, so delete the orphaned `claude/*` one. Note that the *Read and write permissions* radio and this checkbox save independently — setting the radio alone does nothing for this error, so verify with `gh api repos/{owner}/{repo}/actions/permissions/workflow -q .can_approve_pull_request_reviews`.

**Every loop PR shows "1 workflow awaiting approval" and gets reviewed twice.** You have a `pull_request`-triggered workflow alongside the loop — usually `claude-code-review.yml` from `/install-github-app`. Delete it (the loop runs its own review) or accept the banner; adding an `if:` to skip bot PRs removes the duplicate review but not the banner, since the approval gate is evaluated before `if:`.

**Vercel says "No GitHub account found matching the commit author email".** Vercel refuses to build PR previews when the commit author email isn't linked to any GitHub account. Set the loop's `git_user_email` input to an email that is attached to a real GitHub account (GitHub → Settings → Emails).

**"Linear team '…' is missing required status(es): …"** The loop resolved your team but couldn't find all four of `Claude Queue`, `In Progress`, `In Review`, and `Done` by exact name. Create the missing ones per Step 1 — exact names, on the *team* the key points at. A "No Linear team found with key" error means the `linear_team_key` input is wrong or the API key belongs to a different workspace.

**Should `lint` be one of my `check_commands`?** Yes — across projects, lint earns its place: it catches the accessibility, hooks-dependency, and framework-footgun classes that typecheck and tests miss, and that semi-autonomous LLM commits tend to drift on. **But only turn it on once the project is lint-clean.** A gate that fails on pre-existing debt shows red on every loop PR, and you learn to ignore red — worse than no gate. So: run your lint command first; if it's clean, include it; if not, clean the debt (this can be the loop's own first issue) *then* add it. Also scope out false-positive-prone areas — generated code, or imperative graphics/canvas/WebGL/Remotion sub-projects that trip newer rules like the React Compiler `react-hooks/*` set on correct code — by ignoring those paths in your lint config rather than contorting working code. **Clean first, scope false-positives, then gate.**

**My trunk branch isn't called `main` — does this work?** Yes. The loop works on a single trunk branch and opens PRs into it; merging a PR into trunk ships the change and moves the issue to **Done**. If your trunk is named differently (`develop`, `trunk`, `master`), set the loop's `target_branch` input and `linear-merged-sync.yml`'s `branches:` filter to that branch (`ci.yml` needs no edit — it triggers on pushes to every branch), make it the repo's default branch (Step 2.4), and you're done. There is no separate staging or promote step — the review-on-preview gap is the PR itself (e.g. a Vercel preview) before you merge to trunk.

**Why are PRs never auto-merged?** The human review is the safety boundary of the whole system. Claude writes the code, checks run, a second Claude reviews — but nothing reaches your trunk (and ships to production) without a person deciding it should. Merging is also the signal merged-sync keys off.

**What does an idle run cost?** Nearly nothing. When the queue is empty, the run is a single Linear API call and exits in seconds — no Claude invocation at all. Claude only runs (implement, review) when there are queued issues.

**How are UI/visual changes verified?** By the human, on the PR's preview deploy. The loop does not run a browser or take screenshots — it opens the PR, and you review the change on its preview (e.g. a Vercel preview) before merging, the same way you'd review any teammate's PR.

**The cron isn't firing.** Scheduled workflows only run from the repo's **default branch** — make sure that's your trunk branch (Step 2.4). GitHub also delays cron by a few minutes under load, and disables schedules on forks/inactive repos.

## Versioning

Callers pin a tag:

```yaml
uses: iyadbugi/claude-linear-loop/.github/workflows/linear-loop.yml@v5
```

`@v5` is the current stable line (trunk model + In Review stage, rich PR output, push-triggered example CI). Breaking changes to inputs, statuses, or the PR-body contract get a new major tag — `@v4` is trunk without the In Review status (3 statuses), `@v3` still has the Playwright/screenshot UI check, `@v1`/`@v2` are the older two-tier staging model. `@main` is the moving edge; pin it only if you want every change as it lands.
