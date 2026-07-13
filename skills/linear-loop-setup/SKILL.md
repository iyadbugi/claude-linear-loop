---
name: linear-loop-setup
description: Scaffold and verify the claude-linear-loop Linear→PR automation in the current repo — use when setting up the Linear loop on a new project
---

# linear-loop-setup

You are setting up the [claude-linear-loop](https://github.com/iyadbugi/claude-linear-loop) automation (Linear "Claude Queue" → Claude Code → GitHub PR) in the current repository. Work through the five phases below **in order**; do not scaffold files (phase 4) until verification (phases 2–3) has passed or the user has explicitly accepted the gaps. Report a clear checklist of what passed, what you fixed, and what the user still has to do manually.

## Phase 1 — Gather and derive configuration

Collect every value before touching anything:

1. **Linear team key** — always ask the user. It's the prefix in their issue identifiers (the `ABC` in `ABC-123`).
2. **Staging and production branch names** — inspect, then confirm with the user:

   ```bash
   gh repo view --json defaultBranchRef -q .defaultBranchRef.name   # current default branch
   git branch -r                                                     # remote branches
   ```

   The loop requires the **staging branch to be the repo's default branch** (scheduled crons only fire from the default branch). Typical setup: staging branch `staging` (default), production branch `main`. If the repo has only one branch, tell the user a second long-lived branch is needed and agree on names before continuing.
3. **Git author name/email** for the loop's commits — derive a suggestion, then confirm:

   ```bash
   git config user.name; git config user.email
   git log --format='%an <%ae>' -20 | sort | uniq -c | sort -rn | head -5
   ```

   **WARN the user explicitly:** the email must be linked to a real GitHub account (GitHub → Settings → Emails), otherwise Vercel refuses to build PR previews with "No GitHub account found matching the commit author email". Do not accept a made-up or `noreply`-style address without flagging this.
4. **Package manager** — detect from the lockfile in the repo root:

   | Lockfile present | Package manager | `install_command` |
   |---|---|---|
   | `pnpm-lock.yaml` | pnpm | `pnpm install --frozen-lockfile` |
   | `yarn.lock` | yarn | `yarn install --frozen-lockfile` |
   | `bun.lockb` | bun | `bun install --frozen-lockfile` |
   | (else) | npm | `npm ci` |

5. **Check / dev-server commands** — read the scripts that actually exist:

   ```bash
   jq -r '.scripts | keys[]' package.json
   ```

   Build `check_commands` from `<pm> run lint`, `<pm> run typecheck`, `<pm> test` (or `<pm> run test`) — **only for scripts that exist** in `package.json`; never include a command that would fail because the script is missing. Set `dev_server_command` to `<pm> run dev` if a `dev` script exists, and ask what port it serves on (default 3000). **If there is no `test` script, warn the user:** the loop's implement prompt mandates TDD and relies on the check commands to enforce it — without a test command, that enforcement is toothless. Offer to keep going anyway.

   The loop auto-classifies **each** queued issue as UI or non-UI from its text; for **any** UI issue (even a single one) it starts this dev server and drives Playwright to verify the change and save before/after screenshots (uploaded to the run as a `ui-evidence-<identifier>` artifact). So `dev_server_command` / `dev_server_port` matter whenever the project has any UI work — get them right even if UI issues will be rare. `playwright_mcp_version` pins the browser tooling and rarely needs changing.

6. **Lint gate — verify clean before including it (important).** A check command that already fails on pre-existing debt is worse than no gate: every loop PR shows a red `linear-loop/lint`, and the user learns to ignore red — so real regressions slide through unnoticed. Before putting `lint` in `check_commands`, actually run it:

   ```bash
   <pm> run lint    # e.g. pnpm run lint
   ```

   - **Exits 0 (clean):** include `<pm> run lint` in `check_commands`. Going forward the loop keeps it clean.
   - **Fails (pre-existing errors):** do **not** silently include it. Report the error count to the user and explain the choice: (a) clean the debt first, *then* add the lint gate — the loop can even do this as its first real Claude Queue issue; or (b) start without lint in `check_commands` and add it once clean. Also check for false-positive-prone areas (generated code, graphics/canvas/WebGL, Remotion or other imperative sub-projects) — those often trip newer rules like the React Compiler `react-hooks/*` set on correct code; scope them out of the lint config (or lint only the app directory) rather than contorting working code. typecheck + test still gate every PR in the meantime.

   The principle to convey: **lint earns its place across projects** — it catches the accessibility, hooks-dependency, and framework-footgun classes that typecheck and tests miss and that unsupervised LLM commits drift on — **but only when the project is lint-clean when the gate goes on.** Clean first, scope false-positives, then gate.

## Phase 2 — Verify Linear (GraphQL)

Use `LINEAR_API_KEY` from the environment; if unset, ask the user to create a personal API key **with write access** (Linear → Settings → Security & access → Personal API keys) and export it:

```bash
export LINEAR_API_KEY=lin_api_...
```

Query the team and its statuses (this is the exact query shape the loop itself uses):

```bash
TEAM_KEY=ABC   # from phase 1
curl -sS -X POST https://api.linear.app/graphql \
  -H "Authorization: $LINEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg k "$TEAM_KEY" '{query:"query($k:String!){ teams(filter:{ key:{ eq:$k } }){ nodes{ id key name states{ nodes{ id name type } } } } }", variables:{k:$k}}')"
```

- If `.data.teams.nodes` is empty: the team key is wrong or the API key belongs to another workspace. Stop and resolve with the user.
- Save `.data.teams.nodes[0].id` as `TEAM_ID`.
- Check the four required statuses — **exact names AND exact types**:

  | `name` | `type` |
  |---|---|
  | `Claude Queue` | `unstarted` |
  | `In Progress` | `started` |
  | `Staging` | `started` |
  | `Done` | `completed` |

If any are missing, **offer** to create them — run the mutation **only after the user explicitly confirms** (it modifies their Linear team):

```bash
# Repeat per missing status with the right name/type; color is required by Linear.
curl -sS -X POST https://api.linear.app/graphql \
  -H "Authorization: $LINEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg t "$TEAM_ID" --arg n "Claude Queue" --arg ty "unstarted" --arg c "#95a2b3" \
    '{query:"mutation($t:String!,$n:String!,$ty:String!,$c:String!){ workflowStateCreate(input:{ teamId:$t, name:$n, type:$ty, color:$c }){ success } }", variables:{t:$t,n:$n,ty:$ty,c:$c}}')"
```

If the user declines, print these manual instructions instead: *Linear → Settings → your Team → Issue statuses & automations → add `Claude Queue` under the "Unstarted" category, `In Progress` and `Staging` under "Started", `Done` under "Completed" — names must match exactly.* Re-run the query afterwards to confirm.

A mutation failing with a permissions error means the API key is read-only — the loop needs write access regardless; the user must mint a new key.

## Phase 3 — Verify GitHub (`gh`)

```bash
# 1. Both secrets exist
gh secret list          # must show LINEAR_API_KEY and CLAUDE_CODE_OAUTH_TOKEN

# 2. Default branch equals the staging branch
gh repo view --json defaultBranchRef -q .defaultBranchRef.name

# 3. Both branches exist on the remote
git ls-remote --heads origin <staging> <production>

# 4. Actions may create PRs
gh api repos/{owner}/{repo}/actions/permissions/workflow
#    → "can_approve_pull_request_reviews" must be true
```

Fixes to offer (each changes repo settings — confirm first):

```bash
gh secret set LINEAR_API_KEY                 # paste the Linear key
gh secret set CLAUDE_CODE_OAUTH_TOKEN        # user runs `claude setup-token` locally (needs a Claude subscription) and pastes the result
gh repo edit --default-branch <staging>
git push origin HEAD:<staging>               # if a branch is missing, create it from an agreed base
gh api -X PUT repos/{owner}/{repo}/actions/permissions/workflow -F can_approve_pull_request_reviews=true
```

**Branch model — the loop assumes two tiers.** The design needs a staging branch (integration sandbox) *and* a production branch, with the human-gated Promote step between them — that gap is where changes are reviewed and tested on a preview before production. So:

- If the repo already has two long-lived branches under different names (`develop`/`main`, `dev`/`release`), just set `staging_branch` / `production_branch` to match — no branch creation needed.
- If it has only `main`, recommend creating a `staging` branch off it (`git push origin main:staging`) and making it the default. That's the intended model.
- A genuine **single-branch** project (everything ships on merge to `main`, no preview tier) is **not** first-class: merged-sync moves issues to `Staging` expecting a later promotion, so with no second branch they'd never reach `Done`. Either add a staging branch, or tell the user this mode needs a small change (merged-sync → `Done` on merge, and drop the promote caller) before it fits.

Then print this **manual checklist** for what you cannot verify with a user token:

- [ ] The **Claude Code GitHub App** is installed on this repo: <https://github.com/apps/claude> (the `claude-code-action` steps fail without it).
- [ ] The `CLAUDE_CODE_OAUTH_TOKEN` secret really came from `claude setup-token` under an active Claude subscription (you can see the secret *exists*, not that it's valid).
- [ ] If they deploy with Vercel: previews build for PRs/staging, production deploys from the production branch.

## Phase 4 — Scaffold the four caller workflows

Fetch the current templates (pinned line already reads `@v1`) and install them under these exact target paths:

```bash
BASE=https://raw.githubusercontent.com/iyadbugi/claude-linear-loop/v1/examples
curl -fsS "$BASE/linear-loop.caller.yml"        -o .github/workflows/linear-loop.yml
curl -fsS "$BASE/linear-merged-sync.caller.yml" -o .github/workflows/linear-merged-sync.yml
curl -fsS "$BASE/promote.caller.yml"            -o .github/workflows/promote.yml
curl -fsS "$BASE/ci.yml"                        -o .github/workflows/ci.yml
```

**NEVER overwrite an existing file blindly.** If any target path already exists, download to a temp path first, show the user a diff (`diff -u existing new`), and ask before replacing. (This applies especially to an existing `ci.yml`.)

Then edit in the gathered values:

- **All three callers:** `linear_team_key: <TEAM_KEY>` (replace the `ABC` placeholder).
- **`linear-loop.yml`:** `git_user_name`, `git_user_email`; `staging_branch` if not `staging`; uncomment and set `install_command`, `check_commands`, `dev_server_command`, `dev_server_port` when the phase-1 detection differs from the npm defaults. Leave the `concurrency` and `permissions` blocks untouched — the reusable workflow depends on them being set at the caller level. Optional tuning (sane defaults, set only with a reason): `classify_model` (UI/non-UI classifier — default `sonnet`, `haiku` is plenty), `max_issues` (branches/PRs per run — default 3), and `model` / `review_model` / `max_turns`.
- **`linear-merged-sync.yml`:** the `branches: [staging]` trigger filter must name the staging branch.
- **`promote.yml`:** `staging_branch` / `production_branch`.
- **`ci.yml`:** swap the npm steps for the detected package-manager commands; drop steps whose scripts don't exist. This file covers human pushes only — the loop's own PRs get `linear-loop/*` commit statuses from the loop itself (PRs created with `github.token` can't trigger `pull_request` workflows).

All `uses:` lines must stay pinned to `iyadbugi/claude-linear-loop/.github/workflows/...@v1`.

## Phase 5 — Smoke test

1. Commit the four files and push to the **default (staging) branch** — workflows only become dispatchable once they exist on the default branch.
2. With the Linear queue still empty, dispatch and watch:

   ```bash
   gh workflow run "Linear Loop"
   sleep 5
   gh run watch "$(gh run list --workflow='Linear Loop' --limit 1 --json databaseId -q '.[0].databaseId')" --exit-status
   ```

   **Expected: a green run in under a minute**, with the triage job logging `No issues in Claude Queue — nothing to do.` and the implement job skipped. That proves team key, statuses, and `LINEAR_API_KEY` end-to-end. If it fails, read the run log (`gh run view --log-failed`) — the loop's errors name the exact missing piece (unknown team key, missing status, missing write scope).
3. Tell the user how to test the full cycle (do not do this part for them): create a trivial Linear issue (e.g. fix a known typo), drag it to **Claude Queue**, run `gh workflow run "Linear Loop"` again (or wait for the hourly cron), and watch: claim comment + issue moves to **In Progress** → a `claude/*` PR opens with `linear-loop/*` statuses and an automated review comment → they merge it → issue moves to **Staging** → after checking the staging deploy, they run the **Promote to Production** workflow → issue lands in **Done**.

Finish with a summary: values used (team key, branches, author, package manager, commands), what was verified or created in Linear and GitHub, files written, smoke-test result, and the outstanding manual checklist items.
