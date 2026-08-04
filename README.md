# claude-linear-loop

Reusable GitHub Actions workflows that turn a Linear board into a "Linear → Claude Code → GitHub PR" automation loop. You drag an issue into a **Claude Queue** status in Linear; an hourly workflow picks up everything in the queue, classifies each issue as UI or non-UI from its text, and has Claude Code implement each issue on its own branch — one pull request per issue against your trunk branch. UI issues additionally get a live dev server plus Playwright so Claude verifies the change in a real browser and saves before/after screenshots (uploaded to the run as a downloadable artifact). Checks (lint / typecheck / test) run inside the loop and land on each PR as `linear-loop/*` commit statuses, and an automated Claude code review is posted as a PR comment. A human always reviews and merges — PRs are **never** auto-merged. Merging the PR into trunk ships the change and moves the Linear issue straight to **Done**. Linear stays the single source of truth for where each piece of work is.

```
 LINEAR                          GITHUB ACTIONS
 ──────                          ──────────────
┌──────────────┐   hourly cron   ┌─────────────────────────────────────┐
│ Claude Queue │────────────────▶│ fetch queue · classify each issue   │
└──────────────┘                 │ as UI / non-UI · cap at max_issues  │
        ▲                        └──────────────────┬──────────────────┘
        │ retry = drag the                          │ per issue: claim it
        │ issue back here                           │ (→ In Progress), then one
        │ (fails before the claim?                  │ branch + PR into trunk;
        │  auto-retried next hour)                  │ UI issues add a browser
        │                                           ▼ check + before/after shots
┌──────────────┐                 ┌─────────────────────────────────────┐
│ In Progress  │◀── comment ─────│ PR opened · checks as linear-loop/* │
└──────┬───────┘   with PR link  │ statuses · automated code review    │
       │                         └──────────────────┬──────────────────┘
       │                                            ▼
       │                          human reviews & merges the PR
       │                          into trunk (never auto-merged)
       ▼                                            │
┌──────────────┐                                    │
│     Done     │◀── merged-sync ────────────────────┘
└──────────────┘    change is live (production
                    deploys from trunk on merge)
```

## How it works

Two reusable workflows live in this repo. Your project calls them from thin caller workflows (copied from [`examples/`](examples/)):

- **`.github/workflows/linear-loop.yml` — "Linear Loop".** The hourly poller. Fetches every issue in the team's **Claude Queue** status (up to 50 per run, oldest first), classifies each one as UI or non-UI from its title and description with a cheap classify step, and builds a one-entry-per-issue matrix (capped at `max_issues`). Then it fans out one job per issue: the job claims the issue (→ **In Progress**, with a Linear comment), Claude implements the change on a fresh `claude/<identifier>-<run-id>` branch, opens a PR into the trunk branch, runs your check commands (reported as `linear-loop/*` commit statuses on the PR head SHA), and posts an automated code review as a PR comment. UI issues additionally run against a live dev server with Playwright and produce before/after screenshots, uploaded to the run as a `ui-evidence-<identifier>` artifact. Every issue gets a Linear comment with the outcome.
- **`.github/workflows/linear-merged-sync.yml` — "Linear Merged Sync".** Fires when a human merges a PR into the trunk branch. It reads the `<!-- linear-issues: ... -->` marker the loop put in the PR body and moves each named issue to **Done** with a comment — the change is now live. PRs without the marker (your own hand-made PRs) are ignored.

## Prerequisites

- A **Linear** workspace with a team. You need the team key (the `ABC` in `ABC-123`). All lookups are scoped to that team, so other teams and projects in the workspace are unaffected.
- A **GitHub repo** with one long-lived trunk branch that is the repo's **default** branch (e.g. `main`). Crons only fire from the default branch, so that's the branch the loop works on and opens PRs into.
- A **Claude subscription** (for `claude setup-token`) and the [Claude Code CLI](https://claude.com/claude-code) installed locally once, to generate the token.
- Optional: **Vercel** (or similar). With Vercel, preview deploys build for PRs, and production deploys from trunk on merge. The loop is deploy-provider-agnostic — it only manages git and Linear.

## Step 1 — Linear setup

**Create the three statuses.** In Linear: **Settings → your Team → Issue statuses & automations**. The loop needs these exact names with these exact category types:

| Status name | Type (category) | Used for |
|---|---|---|
| `Claude Queue` | unstarted | drag issues here to hand them to the loop |
| `In Progress` | started | set automatically when the loop claims an issue |
| `Done` | completed | set automatically when you merge the loop's PR |

Names must match exactly (including the space in "Claude Queue"). The loop validates all three up front on every run and fails fast with an error naming every missing status, so misconfiguration surfaces on the first run.

**Create a personal API key** with **write** access (the loop updates issue statuses and posts comments): Linear **Settings → Security & access → Personal API keys → New API key**. Keep it for Step 2.

## Step 2 — GitHub setup

1. **Install the Claude Code GitHub App** on the repo: <https://github.com/apps/claude>. The `claude-code-action` steps need it.
2. **Allow Actions to create PRs.** Repo **Settings → Actions → General → Workflow permissions →** enable **"Allow GitHub Actions to create and approve pull requests"**. Without this, the loop cannot open PRs with its workflow token.
3. **Add the two secrets** (repo **Settings → Secrets and variables → Actions**, or via CLI):

   ```bash
   gh secret set LINEAR_API_KEY            # paste the Linear key from Step 1
   claude setup-token                       # run locally; requires a Claude subscription
   gh secret set CLAUDE_CODE_OAUTH_TOKEN    # paste the token it prints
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
- If your project isn't plain npm: `install_command`, `check_commands`, `dev_server_command`, `dev_server_port`.
- In `linear-merged-sync.yml`: the `pull_request` trigger's `branches:` filter must name your trunk branch (`main`), so the sync only fires on merges into trunk.
- `ci.yml` is a plain (non-reusable) CI workflow for *human* pushes — adapt its steps to your stack, and point its `push`/`pull_request` triggers at your trunk branch (`main`). It exists because the loop's own PRs can't trigger it (see Troubleshooting); their checks come from the loop itself.

Keep the `concurrency` and `permissions` blocks from `linear-loop.caller.yml` as-is — a called workflow's own concurrency/permissions are not applied at the caller level, so they must live in your caller.

Commit everything to the **default (trunk) branch** — workflows only run from there.

**Automated alternative:** this repo ships a Claude Code skill at [`skills/linear-loop-setup/`](skills/linear-loop-setup/SKILL.md) that gathers your config, verifies Linear and GitHub, scaffolds these files, and runs the smoke test for you.

## Step 4 — First run

1. With the Linear queue still **empty**, trigger the loop manually: Actions tab → **Linear Loop** → Run workflow, or:

   ```bash
   gh workflow run "Linear Loop"
   ```

   Expect a green run within seconds: the triage job logs `No issues in Claude Queue — nothing to do.` and the implement job is skipped. This proves the team key, statuses, and `LINEAR_API_KEY` are wired correctly.

2. Create a trivial test issue in Linear (e.g. "Fix the typo 'teh' in the footer"), drag it to **Claude Queue**, and dispatch the loop again (or wait for the hourly cron). Watch the full cycle: claim comment + **In Progress** → PR opens into `main` with `linear-loop/*` statuses and a review comment → you merge → issue moves to **Done** with a comment and the change is live.

## Usage

**Day to day:** write issues in Linear as usual; when one is ready for Claude, drag it to **Claude Queue**. The cron runs hourly (top of the hour, UTC; GitHub may delay a few minutes) — or dispatch "Linear Loop" manually for an immediate run. Review the PRs like any teammate's: read the automated review, check the `linear-loop/*` statuses, look at the Vercel preview if you have one, push follow-up commits to the `claude/*` branch if needed (your pushes trigger normal CI), then merge.

**What each Linear comment means:**

| Comment (abridged) | Meaning |
|---|---|
| "Claimed by an automation run… A PR will follow shortly." | The loop picked the issue up and moved it to **In Progress**. |
| "Claude opened a PR… Checks passed." | Success — go review and merge. Also says whether the automated code review was posted on the PR or could not be posted. |
| "Claude opened a PR but checks did not pass cleanly (…)." | PR is open, but some checks failed (their names are listed) or the checks step did not complete. Fix on the branch yourself, or close the PR and drag the issue back to **Claude Queue** to retry. |
| "Claude ran but made no code changes…" | Claude decided no change was needed (or couldn't find one). Left **In Progress** so it won't retry hourly; sharpen the description and re-queue, or close the issue. |
| "The automation run failed for this issue." | Something errored. If the issue shows **In Progress**, drag it back to **Claude Queue** to retry; if it is still in **Claude Queue** (the run died before claiming it), the next hourly run retries it automatically. |
| "Merged into **\<your trunk branch\>** via PR #N — this change is live (or deploying now)." | You merged into trunk; issue is now **Done**. |

**Retrying failures:** any run that fails (or makes no changes) *after* claiming an issue leaves it **In Progress** with a comment explaining why; retry by dragging the issue back to **Claude Queue**. This is deliberate: claimed issues are never auto-requeued, because that would retry the same failure every hour forever. The one exception is a leg that dies *before* its claim — that issue never left **Claude Queue**, so the next hourly run picks it up automatically.

**One PR per issue + automatic UI detection:** the loop processes each queued issue independently — one issue, one branch, one PR (no bundling). Before implementing, a cheap classify step reads every queued issue's title and description and labels each `ui: true` or `ui: false`; at most `max_issues` issues (default 3) are implemented per run, and overflow simply stays in **Claude Queue** for the next hour. Issues classified `ui: true` (visual / layout / styling / interaction / animation changes) get a running dev server and Playwright browser tools so Claude can visually verify the change and capture before/after screenshots before finishing; everything else skips the browser. The classify step runs whenever the queue is non-empty, so even a **single** UI issue gets the browser check. If the classifier fails or returns nothing, every issue defaults to `ui: false` for that run (checks and implementation still run — only the browser step is skipped) and a warning is logged. The implementation prompt requires TDD — test-first for any testable logic — and your `check_commands` enforce it.

## Configuration reference

### `linear-loop.yml` (workflow_call inputs)

| Input | Type | Default | Purpose |
|---|---|---|---|
| `linear_team_key` | string | *(required)* | Linear team key (e.g. `IYA`) — all status lookups are scoped to this team |
| `target_branch` | string | `main` | Trunk branch the loop works on and opens PRs into |
| `model` | string | `sonnet` | Model for the implementation agent |
| `classify_model` | string | `sonnet` | Model for the UI/non-UI classifier (cheap; `haiku` is plenty for this binary decision) |
| `review_model` | string | `sonnet` | Model for the code-review agent |
| `max_issues` | number | `3` | Max issues (branches/PRs) per run; overflow stays queued for the next run |
| `max_turns` | number | `30` | Max agent turns for the implementation step |
| `install_command` | string | `npm ci` | Shell command that installs dependencies |
| `check_commands` | string | `npm run lint` ⏎ `npm run typecheck` ⏎ `npm test` | Newline-separated check commands; each becomes a `linear-loop/*` commit status on the PR |
| `dev_server_command` | string | `npm run dev` | Command that starts the dev server (UI issues only) |
| `dev_server_port` | number | `3000` | Port the dev server listens on |
| `playwright_mcp_version` | string | `0.0.78` | Exact `@playwright/mcp` version (UI issues); the browser install is derived from its own playwright dependency so they can't skew |
| `git_user_name` | string | *(required)* | Commit author name for loop commits |
| `git_user_email` | string | *(required)* | Commit author email — MUST be linked to a GitHub account, or Vercel blocks PR previews |
| `show_full_output` | boolean | `false` | Show Claude's full tool activity in the run log (debugging) |

Secrets: `LINEAR_API_KEY` (required), `CLAUDE_CODE_OAUTH_TOKEN` (required).

**UI screenshots.** For an issue classified `ui: true`, the loop launches the Playwright MCP with an `--output-dir`, the implement prompt asks Claude to save `before.png` and `after.png` of the affected page, and those images are uploaded as a `ui-evidence-<identifier>` workflow **artifact** (14-day retention) that the PR body links to. These are **run artifacts you download**, not inline images — GitHub's API can't attach images inline to PR comments, so there are no thumbnails in the PR itself.

### `linear-merged-sync.yml`

| Input | Type | Default | Purpose |
|---|---|---|---|
| `linear_team_key` | string | *(required)* | Linear team key |

Secrets: `LINEAR_API_KEY` (required).

## Troubleshooting / FAQ

**Why doesn't my normal CI run on the loop's PRs?** GitHub anti-recursion: PRs and pushes made with a workflow's built-in `github.token` do **not** trigger other workflows (`on: pull_request` / `on: push`). That's by design, to prevent infinite loops. So the loop runs your `check_commands` itself and reports each one as a `linear-loop/<name>` **commit status** on the PR head SHA — equivalent signal, different plumbing. Your project's `ci.yml` exists for human-pushed branches and for follow-up commits you push to a `claude/*` branch (those use your personal token, so they trigger workflows normally). Likewise, your *merge* of a loop PR fires `pull_request: closed` normally — that's what drives merged-sync.

**Vercel says "No GitHub account found matching the commit author email".** Vercel refuses to build PR previews when the commit author email isn't linked to any GitHub account. Set the loop's `git_user_email` input to an email that is attached to a real GitHub account (GitHub → Settings → Emails).

**"Linear team '…' is missing required status(es): …"** The loop resolved your team but couldn't find all three of `Claude Queue`, `In Progress`, and `Done` by exact name. Create the missing ones per Step 1 — exact names, on the *team* the key points at. A "No Linear team found with key" error means the `linear_team_key` input is wrong or the API key belongs to a different workspace.

**Should `lint` be one of my `check_commands`?** Yes — across projects, lint earns its place: it catches the accessibility, hooks-dependency, and framework-footgun classes that typecheck and tests miss, and that semi-autonomous LLM commits tend to drift on. **But only turn it on once the project is lint-clean.** A gate that fails on pre-existing debt shows red on every loop PR, and you learn to ignore red — worse than no gate. So: run your lint command first; if it's clean, include it; if not, clean the debt (this can be the loop's own first issue) *then* add it. Also scope out false-positive-prone areas — generated code, or imperative graphics/canvas/WebGL/Remotion sub-projects that trip newer rules like the React Compiler `react-hooks/*` set on correct code — by ignoring those paths in your lint config rather than contorting working code. **Clean first, scope false-positives, then gate.**

**My trunk branch isn't called `main` — does this work?** Yes. The loop works on a single trunk branch and opens PRs into it; merging a PR into trunk ships the change and moves the issue to **Done**. If your trunk is named differently (`develop`, `trunk`, `master`), set the loop's `target_branch` input and the caller triggers (`linear-merged-sync.yml`'s `branches:` filter, `ci.yml`'s triggers) to that branch, make it the repo's default branch (Step 2.4), and you're done. There is no separate staging or promote step — the review-on-preview gap is the PR itself (e.g. a Vercel preview) before you merge to trunk.

**Why are PRs never auto-merged?** The human review is the safety boundary of the whole system. Claude writes the code, checks run, a second Claude reviews — but nothing reaches your trunk (and ships to production) without a person deciding it should. Merging is also the signal merged-sync keys off.

**What does an idle run cost?** Nearly nothing. When the queue is empty, the run is a single Linear API call and exits in seconds — no Claude invocation at all. Claude only runs (classify, implement, review) when there are queued issues. The classify step now runs for **any** non-empty queue — even a single issue — but it is a cheap, short call: a binary UI/non-UI decision made from issue text alone (no repo reasoning), on `classify_model` (`haiku` suffices). So the jump from idle to active is small.

**Where are the UI before/after screenshots?** For an issue classified UI, Claude saves `before.png` and `after.png` during its browser check, and the loop uploads them as a `ui-evidence-<identifier>` **artifact** on the loop run (14-day retention); the PR body links to it. They are downloadable run artifacts, **not** inline images — GitHub's API can't attach images inline to PR comments, so there are no thumbnails in the PR. Open the loop run, download the artifact, unzip to see the pair.

**The cron isn't firing.** Scheduled workflows only run from the repo's **default branch** — make sure that's your trunk branch (Step 2.4). GitHub also delays cron by a few minutes under load, and disables schedules on forks/inactive repos.

## Versioning

Callers pin a tag:

```yaml
uses: iyadbugi/claude-linear-loop/.github/workflows/linear-loop.yml@v1
```

`@v1` is the stable line — breaking changes to inputs, statuses, or the PR-body contract get a new major tag. `@main` is the moving edge; pin it only if you want every change as it lands.
