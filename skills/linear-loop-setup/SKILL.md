---
name: linear-loop-setup
description: One-shot setup of the claude-linear-loop Linear→PR automation (trunk model) in the current repo — auto-detects config, creates the Linear statuses, sets the GitHub secrets, writes the workflows, and smoke-tests. Use when setting up the Linear loop on a project.
---

# linear-loop-setup

You are setting up the [claude-linear-loop](https://github.com/iyadbugi/claude-linear-loop)
automation (Linear **Claude Queue** → Claude Code → GitHub PR) in the **current repository**.
This is the **trunk model**: the loop opens a PR into the repo's trunk (default) branch and
parks the issue **In Review**; a human merges the PR, the change is live, and the issue moves
to **Done**. Lifecycle: Claude Queue → In Progress → In Review → Done. No staging branch,
no promote step.

**Your job is to DO the setup, not to hand the user a checklist.** Auto-detect everything
you can, and *run* the steps yourself (create statuses, set secrets, write files, commit).
Only two things you genuinely cannot do — you MUST pause and wait for the user at each:

> **Browser gate 1 — install the Claude GitHub App** at <https://github.com/apps/claude>
> (the `claude-code-action` steps fail without it).
> **Browser gate 2 — the user mints/pastes secrets**: a Linear **write-scoped** personal
> API key (Linear → Settings → Security & access → Personal API keys), and a
> `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` (needs a Claude subscription; it opens
> its own browser flow).

**Tell the user what's coming, before Phase 1.** The user may have arrived here from a
one-line install with no other context, so open by naming what they'll need in hand —
their **Linear team key** (the `ABC` in `ABC-123`), the ability to mint a **write-scoped
Linear API key**, a **Claude subscription** for `claude setup-token`, and roughly ten
minutes — and warn that the run pauses at the two browser gates above. Getting ambushed
by a credential request mid-run is the main way this setup stalls.

Work the phases in order. Do not write workflow files (Phase 5) until Linear + GitHub verify
(Phases 2–3) pass or the user explicitly accepts a gap. For any action that mutates the
user's Linear workspace, GitHub repo settings, or git history, state exactly what you're
about to run and get a yes first. End with a summary: detected values, what you created/
changed, files written, smoke-test result, and any remaining manual items.

Announce: **"Using linear-loop-setup to set up the trunk-mode Linear loop."**

---

## Phase 0 — Environment preflight (fail loudly, before anything else)

Every later phase shells out to `gh`, `git`, `curl` and `jq`. If one is missing or `gh` isn't
authenticated, the failure surfaces inside a detection step as a confusing error about
something unrelated. Check first:

```bash
git rev-parse --show-toplevel                 # in a git repo at all?
git remote get-url origin                     # has a remote?
gh auth status                                # gh installed AND authenticated?
command -v jq curl                            # both required by later phases
```

- **Not a git repo, or no `origin`** → stop. Ask the user to run this from the repo they want
  the loop on, and to push it to GitHub first. The loop is GitHub Actions; there's nothing to
  set up without a GitHub remote.
- **`gh` missing** → stop; point at <https://cli.github.com>. **`gh` present but not
  authenticated** → have the user run `gh auth login` (it's interactive, so they must run it
  themselves) and wait.
- **`jq` missing** → stop; it's needed to build the Linear GraphQL payloads (`brew install jq`
  / `apt install jq`).
- **Remote isn't GitHub** (GitLab, Bitbucket) → stop and say so plainly. This automation is
  GitHub-Actions-specific and there is no partial setup worth doing.

Report a one-line PASS for each, then continue.

---

## Phase 1 — Detect (ask the user only what you can't infer)

Run these and derive the config. The **only** thing you must ask outright is the Linear team
key — everything else you infer and then confirm in your summary.

```bash
gh repo view --json defaultBranchRef,nameWithOwner -q '{repo: .nameWithOwner, default: .defaultBranchRef.name}'
git config user.name;  git config user.email
git log --format='%an <%ae>' -20 | sort | uniq -c | sort -rn | head -5   # most-frequent authors
ls package-lock.json pnpm-lock.yaml yarn.lock bun.lockb 2>/dev/null       # JS package manager
jq -r '.scripts | keys[]' package.json 2>/dev/null                        # available scripts
ls pyproject.toml requirements.txt go.mod Cargo.toml Gemfile 2>/dev/null  # non-JS stacks
```

- **Linear team key** — ASK. It's the prefix in issue identifiers (the `ABC` in `ABC-123`).
- **Trunk branch** = the repo's **default branch** (from `gh repo view`). In trunk mode the
  loop targets the default branch directly, and crons only fire from the default branch, so
  these are the same branch — no reconfiguration needed. If the repo somehow has no default
  or an unexpected one, confirm with the user.
- **Git author name/email** for loop commits — suggest from `git config` / the frequent-author
  list, then confirm. **Warn explicitly:** the email must be linked to a real GitHub account
  (GitHub → Settings → Emails) or Vercel refuses PR-preview builds ("No GitHub account found
  matching the commit author email"). Don't accept a `noreply`/made-up address without flagging.
- **Package manager** from the lockfile:

  | Lockfile | `install_command` |
  |---|---|
  | `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
  | `yarn.lock` | `yarn install --frozen-lockfile` |
  | `bun.lockb` | `bun install --frozen-lockfile` |
  | `package-lock.json`, or a `package.json` with no lockfile | `npm ci` (`npm install` if there's no lockfile) |

- **Not a JavaScript project?** If there's no `package.json` at all, do **not** fall through to
  `npm ci` — that would write a caller that fails on the first real run. Detect what the repo
  actually is and propose commands from it, then confirm both with the user:

  | Marker | Likely `install_command` | Likely `check_commands` |
  |---|---|---|
  | `pyproject.toml` / `requirements.txt` | `uv sync` / `pip install -r requirements.txt` | `ruff check .`, `mypy .`, `pytest` |
  | `go.mod` | `go mod download` | `go vet ./...`, `go test ./...` |
  | `Cargo.toml` | `cargo fetch` | `cargo clippy -- -D warnings`, `cargo test` |
  | `Gemfile` | `bundle install` | `bundle exec rubocop`, `bundle exec rspec` |
  | anything else | ask outright | ask outright |

  Only propose a command you've confirmed exists (the tool is a real dependency, the script is
  really defined) — the same rule as the npm case below. Run each candidate once to check it
  passes before including it. Also drop the `actions/setup-node` step from the `ci.yml`
  template in Phase 5 and use the matching setup action (`setup-python`, `setup-go`,
  `setup-ruby`, …) or leave the runner's preinstalled toolchain.

- **check_commands (JS projects)** — build from `<pm> run lint`, `<pm> run typecheck`,
  `<pm> test`/`<pm> run test`, **only for scripts that exist** in `package.json`. Never include
  a command whose script is missing. Whatever the stack: if there's no test command at all,
  warn that the implement prompt mandates TDD and leans on the checks to enforce it — without
  a test command that's toothless. Offer to continue anyway.
- **Lint gate — run it before including it.** A check that already fails on pre-existing debt
  trains the user to ignore red, so real regressions slip through. Run the lint command
  (`<pm> run lint`, or the stack's equivalent from the table above):
  - Exits 0 → include it in `check_commands`.
  - Fails → do **not** silently include it. Report the error count and offer: (a) clean the
    debt first (the loop can even do it as its first Claude Queue issue), then add lint; or
    (b) start with typecheck+test only and add lint once clean. Scope out false-positive-prone
    areas (generated code, canvas/WebGL, Remotion) rather than contorting working code.

---

## Phase 2 — Verify Linear, then create the 4 statuses

Trunk mode needs exactly **four** statuses (names AND category types must match):

| `name` | `type` |
|---|---|
| `Claude Queue` | `unstarted` |
| `In Progress` | `started` |
| `In Review` | `started` |
| `Done` | `completed` |

Get the write-scoped key into the environment (this is **browser gate 2**, first half — the
user mints and pastes it):

```bash
export LINEAR_API_KEY=lin_api_...
```

**Read-only probe first — fail fast if the key is bad before creating anything:**

```bash
TEAM_KEY=ABC   # from Phase 1
curl -sS -X POST https://api.linear.app/graphql \
  -H "Authorization: $LINEAR_API_KEY" -H "Content-Type: application/json" \
  -d "$(jq -n --arg k "$TEAM_KEY" '{query:"query($k:String!){ teams(filter:{ key:{ eq:$k } }){ nodes{ id key name states{ nodes{ id name type } } } } }", variables:{k:$k}}')"
```

- Empty `.data.teams.nodes` → wrong team key or the key belongs to another workspace. Stop and
  resolve with the user.
- Save `.data.teams.nodes[0].id` as `TEAM_ID`. Read the existing `states` to see which of the
  four already exist (by exact name).
- **Leftover `Staging` status?** If the team has a state named `Staging` (a leftover from the
  v1/v2 two-tier model) and no `In Review`, offer the user a choice instead of blindly creating
  a new state: **rename** `Staging` → `In Review` (keeps issue history; `workflowStateUpdate`
  mutation with `input:{ name:"In Review" }`, or Linear UI → Settings → team → Issue statuses),
  or **archive** `Staging` (`workflowStateArchive`, or the UI) and create `In Review` fresh.
  The workflows look states up by name only, so either path works.

**Create only the missing statuses** (after telling the user which you'll add — this mutates
their Linear team). Linear requires a color:

```bash
# Repeat per missing status with the right name/type. Colors are examples.
create_state() {  # $1=name  $2=type  $3=color
  curl -sS -X POST https://api.linear.app/graphql \
    -H "Authorization: $LINEAR_API_KEY" -H "Content-Type: application/json" \
    -d "$(jq -n --arg t "$TEAM_ID" --arg n "$1" --arg ty "$2" --arg c "$3" \
      '{query:"mutation($t:String!,$n:String!,$ty:String!,$c:String!){ workflowStateCreate(input:{ teamId:$t, name:$n, type:$ty, color:$c }){ success stateId } }", variables:{t:$t,n:$n,ty:$ty,c:$c}}')"
}
create_state "Claude Queue" unstarted "#95a2b3"
create_state "In Progress"  started   "#f2c94c"
create_state "In Review"    started   "#26b5ce"
create_state "Done"         completed "#4cb782"
```

Check each response has `.data.workflowStateCreate.success == true`. A permissions error means
the key is read-only — the loop needs write access regardless, so the user must mint a new key.
Re-run the probe query to confirm all four now resolve.

> **If `workflowStateCreate` doesn't work with raw GraphQL** (unexpected schema/permission
> issue you can't resolve): fall back to the **Linear MCP** if it's connected in this session
> — search for a workflow-state / status creation tool via ToolSearch and use it to create the
> four states. If neither works, print the manual instructions: *Linear → Settings → your Team
> → Issue statuses & automations → add `Claude Queue` (Unstarted), `In Progress` (Started),
> `In Review` (Started), `Done` (Completed) — names exact.* Note the raw-GraphQL runtime calls
> in the workflows are unaffected either way; this fallback is only for the one-time status
> creation.

---

## Phase 3 — Verify & fix GitHub

```bash
gh secret list                                               # want LINEAR_API_KEY + CLAUDE_CODE_OAUTH_TOKEN
gh repo view --json defaultBranchRef -q .defaultBranchRef.name
gh api repos/{owner}/{repo}/actions/permissions/workflow -q .can_approve_pull_request_reviews
```

Fix what's missing (each mutates repo state — confirm first):

```bash
gh secret set LINEAR_API_KEY                 # paste the same Linear key
gh secret set CLAUDE_CODE_OAUTH_TOKEN        # browser gate 2, second half: user runs `claude setup-token` locally, pastes result
gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow -F can_approve_pull_request_reviews=true
```

**Branch model — trunk needs nothing extra.** The loop targets the default branch and the cron
fires from the default branch, so as long as the repo has a normal default branch you're done.
There is no second/staging branch to create and no default-branch switch to make.

---

## Phase 4 — Preflight (turn silent failures into named ones)

These three break *later* (at first PR / first preview) and are invisible at setup unless you
probe them now. Run each and report a clear PASS/WARN:

1. **Claude App installed on the repo** — the `claude-code-action` steps need it:
   ```bash
   gh api repos/{owner}/{repo}/installation -q '.app_slug' 2>/dev/null   # expect: claude
   ```
   If this 404s / isn't `claude`, this is **browser gate 1**: send the user to
   <https://github.com/apps/claude> to install it, and wait.
2. **Author email resolves to a GitHub account** (the Vercel preview footgun):
   ```bash
   gh api "search/users?q=$GIT_EMAIL+in:email" -q '.total_count'   # want >= 1
   ```
   If 0, warn: Vercel will refuse PR-preview builds for commits from this author; use an email
   that's added+verified on a GitHub account.
3. **`CLAUDE_CODE_OAUTH_TOKEN` looks valid** — you can confirm the secret *exists* (Phase 3) but
   not that it's valid. Note this in the summary and tell the user to regenerate with
   `claude setup-token` if the first real run fails auth.

---

## Phase 5 — Write the three caller workflows

Write these three files (there is **no promote workflow** in trunk mode), substituting the
Phase-1 values. **Never blind-overwrite:** if a target path exists, diff the new content
against it and ask before replacing (especially an existing `ci.yml`). All `uses:` lines stay
pinned to `@v5`.

> **Pre-existing `on: pull_request` workflows?** If the repo already has CI workflows this
> skill doesn't own that trigger on `pull_request`, warn the user: since June 2026, PRs opened
> by `github-actions[bot]` (every loop PR) put those runs in an approval-required state — a
> permanent "1 workflow awaiting approval" prompt on each loop PR, with **no repo setting to
> disable it**. Offer to migrate their triggers to `push` (same pattern as the `ci.yml` below);
> if they decline, they'll click "Approve workflows to run" (or just ignore the banner) on
> every loop PR.

**`.github/workflows/linear-loop.yml`** (fill `linear_team_key`, `target_branch` = the default
branch, `git_user_name`, `git_user_email`; uncomment/override `install_command` and
`check_commands` only where they differ from the npm defaults). Keep the `concurrency` +
`permissions` blocks — the reusable workflow relies on them at the caller level.

```yaml
name: Linear Loop
on:
  schedule:
    - cron: "0 * * * *"
  workflow_dispatch: {}
concurrency:
  group: linear-loop
  cancel-in-progress: false
permissions:
  contents: write
  pull-requests: write
  statuses: write
  id-token: write
  actions: read
jobs:
  loop:
    uses: iyadbugi/claude-linear-loop/.github/workflows/linear-loop.yml@v5
    with:
      linear_team_key: ABC          # ← team key
      target_branch: main           # ← the repo's default/trunk branch
      git_user_name: "Your Name"
      git_user_email: "you@example.com"
      # check_commands: |           # ← uncomment/adjust per Phase 1 (only scripts that exist)
      #   npm run typecheck
      #   npm test
      # install_command: npm ci
    secrets:
      LINEAR_API_KEY: ${{ secrets.LINEAR_API_KEY }}
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

**`.github/workflows/linear-merged-sync.yml`** (set `branches:` to the trunk branch and
`linear_team_key`):

```yaml
name: Linear Merged Sync
on:
  pull_request:
    types: [closed]
    branches: [main]                # ← trunk branch
jobs:
  sync:
    if: github.event.pull_request.merged == true
    uses: iyadbugi/claude-linear-loop/.github/workflows/linear-merged-sync.yml@v5
    with:
      linear_team_key: ABC          # ← team key
    secrets:
      LINEAR_API_KEY: ${{ secrets.LINEAR_API_KEY }}
```

**`.github/workflows/ci.yml`** (checks for human pushes — the loop's own PRs get
`linear-loop/*` statuses from the loop run itself; adapt the steps to the detected package
manager and drop steps whose scripts don't exist). The trigger is `push`, **deliberately not
`pull_request`**: bot-opened PRs would queue an approval-gated `pull_request` run (June-2026
GitHub change, no setting to disable), while the loop's own pushes never fire `push` workflows
(anti-recursion) and human pushes run CI normally, attaching to any PR via the head SHA:

```yaml
name: CI
on:
  push:
    branches: ["**"]                # every branch; NOT pull_request (see above)
jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci                 # ← detected install_command
      - run: npm run typecheck      # ← only steps whose scripts exist; keep in sync with check_commands
      - run: npm test
```

---

## Phase 6 — Commit, push, and smoke-test

1. Commit the three files and push to the **default branch** (workflows only become
   dispatchable once they exist on the default branch). Use the confirmed git author.
2. Smoke-test with an **empty** Claude Queue:

   ```bash
   gh workflow run "Linear Loop"
   sleep 5
   gh run watch "$(gh run list --workflow='Linear Loop' --limit 1 --json databaseId -q '.[0].databaseId')" --exit-status
   ```

   **Expected: green in under a minute**, the triage job logging
   `No issues in Claude Queue — nothing to do.` and implement skipped. That proves team key,
   the four statuses, and `LINEAR_API_KEY` end-to-end. If it fails,
   `gh run view --log-failed` — the loop's errors name the exact missing piece.
3. Tell the user how to test the full cycle (don't do this part for them): create a trivial
   Linear issue, drag it to **Claude Queue**, run `gh workflow run "Linear Loop"` (or wait for
   the hourly cron), and watch: claim comment + **In Progress** → a `claude/*` PR opens into the
   trunk branch with `linear-loop/*` statuses and a loop report (checks + automated review), and
   the issue moves to **In Review** → they merge the PR → the change is live and the issue moves
   to **Done**.

Finish with the summary described at the top.
