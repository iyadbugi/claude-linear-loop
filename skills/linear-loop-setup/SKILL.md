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

> **Browser gate 1 — install the Claude GitHub App.** Easiest path: have the user run
> `/install-github-app` in this session (see Phase 3a — it also mints and sets
> `CLAUDE_CODE_OAUTH_TOKEN`, and it adds two workflows, one of which you must deal with).
> Manual path: <https://github.com/apps/claude>. Either way the `claude-code-action`
> steps fail without it.
> **Browser gate 2 — the user mints/pastes secrets**: a Linear **write-scoped** personal
> API key (Linear → Settings → Security & access → Personal API keys), and — only if
> `/install-github-app` didn't already set it — a `CLAUDE_CODE_OAUTH_TOKEN` from
> `claude setup-token` (needs a Claude subscription; it opens its own browser flow).

**Tell the user what's coming, before Phase 1.** The user may have arrived here from a
one-line install with no other context, so open by naming what they'll need in hand —
their **Linear team key** (the `ABC` in `ABC-123`), the ability to mint a **write-scoped
Linear API key**, a **Claude subscription** for `claude setup-token`, and roughly ten
minutes — and warn that the run pauses at the two browser gates above. Getting ambushed
by a credential request mid-run is the main way this setup stalls.

**Also warn, up front, that you'll hand back 1–3 commands to run themselves.** Writing repo
secrets and repo settings (`gh secret set`, `gh api -X PUT .../actions/permissions/*`) is
routinely refused by the permission classifier no matter how the call is phrased. That is
expected, not a bug, and not something to retry or work around. When it happens: don't
re-run a variant, don't stall the whole setup on it — do every unblocked step first, then
hand the user the exact commands, each on **its own line prefixed with `!`** so they execute
in this session. Keep each one short: long one-liners get truncated on paste (this has
already broken a real setup — a `-F can_approve_pull_request_reviews=true` flag arrived
cut in half), so prefer the `--input -` forms below or the GitHub UI over a wide command.

For any action that mutates the user's Linear workspace, GitHub repo settings, or git history,
state exactly what you're about to run and get a yes first. End with a summary: detected
values, what you created/changed, files written, smoke-test result, and any remaining manual
items.

Announce: **"Using linear-loop-setup to set up the trunk-mode Linear loop."**

---

## The gate protocol (governs every phase — read before Phase 0)

**Each phase ends in a gate. You do not start phase N+1 until phase N's gate passes.** Every
gate is a command whose output you must actually look at — never a belief, never "the user said
they did it", never "that step returned no error so it must be fine".

This matters because every expensive failure in this setup has the same shape: a missing piece
from an early phase stays invisible until something far downstream dies, after real time and
real tokens are spent. A wrong Linear key surfaces as a confusing GraphQL error three phases
later. A missing Actions permission surfaces at the end of a full paid Claude implement run.
Gating early converts all of those into a ten-second failure at the step that owns them.

**Run the gate, paste the actual output, and state PASS or BLOCKED.** Then:

- **PASS** → say which phase you're starting next, and go.
- **BLOCKED** → stop. Do not start the next phase, do not "come back to it later", do not do
  the next phase's work in the meantime because it's unblocked. Say exactly which check failed,
  what its output was, and what the user needs to do. Then wait.

**The one legal exception:** the user may explicitly waive a gate after you've told them what
breaks. Record the waiver in the final summary as an outstanding item. A gate is never waived
silently, never waived by you, and **Gate 3c is never waived at all** — proceeding past it
guarantees a failed run that costs a full Claude implement.

**Re-verify, don't remember.** When a user says they've done a manual step, re-run that phase's
gate before believing it. Settings pages have multiple independent Save buttons, and pasted
commands get truncated — both have already produced a "done" that wasn't. The gate is the
source of truth, not the conversation.

**Track the phases as a visible checklist** (a todo per phase, gate included) so the user can
see where the run stopped and what's left. If the session is interrupted and resumed, re-run
the gates for phases already marked done rather than trusting the checklist.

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

- **Not a git repo, or no `origin`** → the loop is GitHub Actions; there's nothing to set up
  without a GitHub remote. If the directory is clearly the project the user means, offer to
  bootstrap it rather than bouncing them: `git init` + initial commit + `gh repo create --source=. --private --push`.
  Before that first commit, list what would be staged and scan it for credentials — `.env`,
  key files, tokens in config — and confirm `.gitignore` covers them. Otherwise stop and ask
  them to run this from the repo they want the loop on.
- **`gh` missing** → stop; point at <https://cli.github.com>. **`gh` present but not
  authenticated** → have the user run `gh auth login` (it's interactive, so they must run it
  themselves) and wait.
- **`jq` missing** → stop; it's needed to build the Linear GraphQL payloads (`brew install jq`
  / `apt install jq`).
- **Remote isn't GitHub** (GitLab, Bitbucket) → stop and say so plainly. This automation is
  GitHub-Actions-specific and there is no partial setup worth doing.

> ### Gate 0 — all four must pass before Phase 1
> ```bash
> git rev-parse --show-toplevel >/dev/null && echo "repo OK" \
>   && git remote get-url origin | grep -q github.com && echo "github remote OK" \
>   && gh auth status >/dev/null 2>&1 && echo "gh auth OK" \
>   && command -v jq >/dev/null && command -v curl >/dev/null && echo "jq+curl OK"
> ```
> Four `OK` lines → PASS. Anything missing → BLOCKED; fix that one thing and re-run the gate.
> Do not start detection with a broken `gh` and hope it only matters later — every remaining
> phase shells out to it.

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

> ### Gate 1 — a confirmed value for every caller input before Phase 2
> Print the detected config as a table and get an explicit yes. Every one of these ends up
> baked into a workflow file in Phase 5, and a wrong one is only discovered on a real run:
>
> | Value | Must be |
> |---|---|
> | `linear_team_key` | stated by the user (never guessed) |
> | `target_branch` | the repo's actual default branch |
> | `git_user_name` / `git_user_email` | confirmed by the user, email flagged if unlinked |
> | `install_command` | matched to a lockfile/manifest that exists |
> | `check_commands` | **each one executed locally and observed to exit 0** |
>
> No blanks, no "we'll figure it out in Phase 5", no check command you haven't run. An
> unverified check command becomes a red status on every future PR. → PASS only when the user
> has confirmed the table.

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

> ### Gate 2 — all four statuses resolve before Phase 3
> Re-run the read-only probe from the top of this phase and count the matches — don't trust
> the create responses you just saw:
> ```bash
> curl -sS -X POST https://api.linear.app/graphql \
>   -H "Authorization: $LINEAR_API_KEY" -H "Content-Type: application/json" \
>   -d "$(jq -n --arg k "$TEAM_KEY" '{query:"query($k:String!){ teams(filter:{ key:{ eq:$k } }){ nodes{ states{ nodes{ name type } } } } }", variables:{k:$k}}')" \
> | jq '[.data.teams.nodes[0].states.nodes[]
>        | select((.name=="Claude Queue" and .type=="unstarted")
>              or (.name=="In Progress"  and .type=="started")
>              or (.name=="In Review"    and .type=="started")
>              or (.name=="Done"         and .type=="completed"))] | length'
> ```
> Output `4` → PASS. Anything less → BLOCKED; name which of the four is missing or has the
> wrong category type and fix it before Phase 3. The loop validates all four on every run and
> hard-errors, so a gap here is a guaranteed failure, not a maybe.

---

## Phase 3 — Verify & fix GitHub

Do 3a **before** 3b: the app install can hand you one of the two secrets for free.

### 3a — Claude GitHub App (browser gate 1)

```bash
gh api repos/{owner}/{repo}/installation -q '.app_slug' 2>/dev/null   # expect: claude
```

If that 404s or isn't `claude`, stop and ask the user to run **`/install-github-app`** in this
session (you cannot run it for them). Prefer it over the raw <https://github.com/apps/claude>
link: it installs the app *and* mints + sets `CLAUDE_CODE_OAUTH_TOKEN` as a repo secret, which
removes half of browser gate 2.

**But it also opens and merges a PR adding two workflows of its own — check for them
afterwards and deal with `claude-code-review.yml` before Phase 5:**

It merges that PR into the default branch itself, so pull before you look — otherwise the files
are on the remote and invisible locally, and your Phase 5 commit lands on a stale base:

```bash
git pull --ff-only
ls .github/workflows/claude.yml .github/workflows/claude-code-review.yml 2>/dev/null
```

- `claude.yml` — harmless. Fires on `@claude` mentions in issues/PR comments. No overlap with
  the loop. Leave it.
- `claude-code-review.yml` — **collides with the loop.** It triggers on `on: pull_request`, so
  every loop PR (opened by `github-actions[bot]`) gets (1) a permanent *"1 workflow awaiting
  approval"* banner — the June-2026 approval gate, with no repo setting to disable it — and
  (2) a second Claude review duplicating the loop's own, at double the token spend. Explain
  both costs and offer: **delete it**, or **keep it** and live with the banner + duplicate.
  Do not offer an `if:` guard as the fix — skipping bot PRs stops the wasted review but
  **not** the banner, because the approval gate is evaluated before any `if:` is.

> ### Gate 3a — app installed before you ask for secrets
> ```bash
> gh api repos/{owner}/{repo}/installation -q '.app_slug'    # must print: claude
> ```
> Prints `claude` → PASS. 404 or anything else → BLOCKED; wait for the user to finish
> `/install-github-app`. Do not proceed to 3b on a promise — if they ran it, this gate costs
> a second to confirm, and if it silently failed you've saved them the whole rest of the setup.

### 3b — Secrets (browser gate 2)

```bash
gh secret list                               # want LINEAR_API_KEY + CLAUDE_CODE_OAUTH_TOKEN
```

Set whichever is missing (mutates repo state — confirm first):

```bash
gh secret set LINEAR_API_KEY                 # paste the same Linear key from Phase 2
gh secret set CLAUDE_CODE_OAUTH_TOKEN        # only if 3a didn't set it; user runs `claude setup-token` locally
```

If the key is already in a local `.env`, this form pipes it straight through stdin — nothing is
printed to the terminal or exposed in the process list, and there's no paste step to fumble:

```bash
grep '^LINEAR_API_KEY=' .env | cut -d= -f2- | tr -d '\n' | gh secret set LINEAR_API_KEY
```

Expect `gh secret set` to be **blocked by the permission classifier**. When it is, hand the
user the line prefixed with `!` (see the intro) rather than retrying it.

> ### Gate 3b — both secrets present before 3c
> ```bash
> gh secret list --json name -q '.[].name' | sort | grep -E 'LINEAR_API_KEY|CLAUDE_CODE_OAUTH_TOKEN'
> ```
> Both names listed → PASS. Either missing → BLOCKED; wait for the user to run the handed-back
> `!` command. Note what this gate can and cannot prove: it confirms the secrets **exist**, not
> that their values are valid. `LINEAR_API_KEY` gets truly proven by the Gate 6 smoke test;
> `CLAUDE_CODE_OAUTH_TOKEN` is not proven until the first real issue run — say so rather than
> implying green means working.

### 3c — Actions permissions (hard gate — do not skip or defer)

```bash
gh api repos/{owner}/{repo}/actions/permissions/workflow \
  -q '{default: .default_workflow_permissions, approve: .can_approve_pull_request_reviews}'
```

You need `can_approve_pull_request_reviews: true`. **This is the single most expensive thing to
get wrong in the whole setup.** It is invisible until the first real issue, and then it fails at
the very end of a full Claude implement run — code written, tests run, branch pushed — with:

```
pull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests
```

so the user pays for the entire run and gets no PR. Set both fields in one call:

```bash
gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow \
  --input - <<'JSON'
{"default_workflow_permissions":"write","can_approve_pull_request_reviews":true}
JSON
```

(`default_workflow_permissions: write` isn't strictly required — the caller declares its own
`permissions:` block, which outranks the repo default — but setting it removes a whole class of
confusing later failures for free.)

This call is also usually classifier-blocked. If so, give the user **both** routes and let them
pick; the UI is the more reliable one because it can't be truncated on paste:

> **UI:** `https://github.com/{owner}/{repo}/settings/actions` → scroll to the **Workflow
> permissions** section at the **bottom** of the page → select **Read and write permissions**
> → tick **"Allow GitHub Actions to create and approve pull requests"** → **Save**.
> Not to be confused with the **Fork pull request workflows** section higher up the page, which
> has its own checkboxes and its own Save button and is irrelevant here — users reliably land
> there first, so name the distinction before they go looking.
> **CLI:** the heredoc above, pasted as a block.

> ### Gate 3c — the one gate that is never waived
> ```bash
> gh api repos/{owner}/{repo}/actions/permissions/workflow -q .can_approve_pull_request_reviews
> ```
> Prints exactly `true` → PASS. Prints `false` → BLOCKED, full stop.
>
> The radio and the checkbox save independently, and the checkbox silently not saving is a
> known, observed failure — one setup had `default_workflow_permissions: write` land while
> `can_approve_pull_request_reviews` stayed `false`, and the next real run died at `gh pr
> create` after writing the code. So: **do not take "done" for an answer, re-run this gate
> after every attempt**, and if it still reads `false`, walk the user through the UI route
> field by field rather than re-sending the CLI command.
>
> Unlike every other gate, this one cannot be waived on the user's say-so. Not because their
> judgment doesn't count, but because there is no degraded mode to accept — the loop will
> write a branch, run checks, and then fail, every time, at full cost. If the user wants to
> continue anyway, you may finish Phases 4–5 and commit the workflows, but you must **not**
> reach the end of Phase 6 that tells them to queue a real issue. Say plainly: the loop is
> installed but cannot open PRs until this reads `true`.

**Branch model — trunk needs nothing extra.** The loop targets the default branch and the cron
fires from the default branch, so as long as the repo has a normal default branch you're done.
There is no second/staging branch to create and no default-branch switch to make.

---

## Phase 4 — Preflight (turn silent failures into named ones)

These three break *later* (at first PR / first preview) and are invisible at setup unless you
probe them now. Run each and report a clear PASS/WARN:

1. **Claude App + Actions permissions still hold** — re-confirm the two Phase-3 gates rather
   than trusting they stuck, since both can be undone by a stray settings save:
   ```bash
   gh api repos/{owner}/{repo}/installation -q '.app_slug'                                  # expect: claude
   gh api repos/{owner}/{repo}/actions/permissions/workflow -q .can_approve_pull_request_reviews  # expect: true
   ```
2. **Author email resolves to a GitHub account** (the Vercel preview footgun):
   ```bash
   gh api "search/users?q=$GIT_EMAIL+in:email" -q '.total_count'   # want >= 1
   ```
   If 0, warn: Vercel will refuse PR-preview builds for commits from this author; use an email
   that's added+verified on a GitHub account.
3. **`CLAUDE_CODE_OAUTH_TOKEN` looks valid** — you can confirm the secret *exists* (Phase 3) but
   not that it's valid. Note this in the summary and tell the user to regenerate with
   `claude setup-token` if the first real run fails auth.

> ### Gate 4 — probe 1 is blocking, 2 and 3 are not
> Probe 1 re-asserts Gates 3a and 3c: if either has drifted, you are BLOCKED and back in Phase
> 3 — do not write workflow files against a repo that can't run them. Probes 2 and 3 are
> **WARN, not BLOCK**: they degrade preview builds and surface at first auth, neither of which
> stops the loop from working. Report each as PASS or WARN with the reason, carry every WARN
> into the final summary as an outstanding item, and continue.

---

## Phase 5 — Write the three caller workflows

Write these three files (there is **no promote workflow** in trunk mode), substituting the
Phase-1 values. **Never blind-overwrite:** if a target path exists, diff the new content
against it and ask before replacing (especially an existing `ci.yml`). All `uses:` lines stay
pinned to `@v5`.

> **Pre-existing `on: pull_request` workflows?** If the repo already has CI workflows this
> skill doesn't own that trigger on `pull_request` (including `claude-code-review.yml`, if the
> user kept it in Phase 3a), warn the user: since June 2026, PRs opened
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

> ### Gate 5 — the files parse and reference real things, before you commit them
> ```bash
> grep -n "ABC\|Your Name\|you@example.com" .github/workflows/*.yml   # must return nothing
> # YAML parse check, if a parser is available (skip cleanly if not):
> for f in .github/workflows/linear-loop.yml .github/workflows/linear-merged-sync.yml .github/workflows/ci.yml; do
>   python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1])); print(sys.argv[1], 'parses')" "$f" 2>/dev/null \
>     || echo "$f — no local YAML parser; GitHub will validate on push"
> done
> ```
> The placeholder grep must be **empty** — that part is blocking. A leftover `ABC` team key or
> `you@example.com` author is the classic copy-paste miss and produces a run that fails on the
> first Linear call. The parse check is best-effort: if PyYAML isn't installed, don't install
> it, just note that Gate 6's dispatch will catch a malformed file (`gh workflow run` fails
> outright on one). Also confirm by eye: `target_branch` and the merged-sync `branches:` filter
> both name the real default branch, and every `uses:` is pinned `@v5`.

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

   **Say what this test does *not* prove.** The empty-queue path never reaches the implement
   job, so it exercises nothing downstream of triage: not `CLAUDE_CODE_OAUTH_TOKEN`, not the
   Claude App install, not PR creation. Those are first proven by the first real issue — which
   is exactly why Phase 3c must read `true` before anyone queues one.

> ### Gate 6 — green idle run, and 3c still true, before anyone queues a real issue
> ```bash
> gh run list --workflow='Linear Loop' --limit 1 --json conclusion -q '.[0].conclusion'   # want: success
> gh api repos/{owner}/{repo}/actions/permissions/workflow -q .can_approve_pull_request_reviews  # want: true
> ```
> `success` **and** `true` → PASS; only now tell the user to queue a real issue. Anything else
> → BLOCKED: a real run from here burns a full Claude implement and dies at `gh pr create`.
> This is the last cheap checkpoint in the whole setup — everything after it costs tokens.

3. **Only once Gate 6 passes**, tell the user how to test the full cycle (don't do this part
   for them, and don't queue an issue on their behalf): create a trivial
   Linear issue, drag it to **Claude Queue**, run `gh workflow run "Linear Loop"` (or wait for
   the hourly cron), and watch: claim comment + **In Progress** → a `claude/*` PR opens into the
   trunk branch with `linear-loop/*` statuses and a loop report (checks + automated review), and
   the issue moves to **In Review** → they merge the PR → the change is live and the issue moves
   to **Done**.

Finish with the summary described at the top.
