<!-- kata:agents:base:begin -->
## Shared conventions

This file is the agent-agnostic source of truth (per the
[agents.md](https://agents.md) convention). Codex and Claude Code
(>=2.1.277) read it directly; the `GEMINI.md` file is a thin shim
for tools that don't yet auto-load `AGENTS.md`.
**Edit AGENTS.md, not the shim.**

### Git workflow

- **No direct push to `main`.** Open a PR.
  - Exception: trivial typo / whitespace / docs wording fixes.
- Branch names: `feat/...`, `fix/...`, `chore/...`.
- **PR titles + bodies in English. Commit messages in English.**
  Issues (titles, bodies, comments) and PR review comments too: GitHub
  is a worldwide surface, so everything written there is English in every
  repo, whatever language the task or the conversation was in.
- **Releases are PR-driven and tagging is automatic** — in repos that
  ship a release pipeline. Bump the version in the project's own
  manifest in a `chore/release-vX.Y.Z` PR; on merge to `main` the
  language layer's `auto-tag.yml` detects the bump, pushes the
  `vX.Y.Z` tag, and that tag is what fires `release.yml`. **Do not run
  `git tag` by hand** — the bot tag will collide and the manual push
  fails. The specifics belong to the layers shipping those two
  workflows, which are not the same layer: `kata:agents:rust:*` for
  which file holds the version and for `auto-tag.yml`,
  `kata:agents:rust-{cli,lib}:*` for what `release.yml` builds and
  publishes. A repo with no `auto-tag.yml` has no release pipeline at
  all: nothing tags, and the version field in its manifest may well
  be decoration.

### Pre-merge review

Review happens **before the pull request, on the operator's machine**,
via [magi](https://github.com/yukimemi/magi). This layer no longer
ships PR-side review bots: `claude-review.yml` and `claude.yml` were
removed from it. Their scope was
human-authored PRs — their own job-level `if:` already excluded
`chore/release-*`, `kata-apply/auto`, `apm-bump/auto` and
Renovate / Dependabot — which is exactly the set magi reviews, so
keeping them meant reviewing the same diff twice, a
`CLAUDE_CODE_OAUTH_TOKEN` secret per repository, Actions minutes on
private repos, and one trap that silently cost reviews: a PR editing
either workflow was skipped by `claude-code-action`'s
workflow-validation check and merged with a green check and no
review attached.

**"Removed" is a statement about this template layer, not about
every repo's current state.** Dropping a `[[file]]` entry stops kata
from managing the rendered file — it does not delete it. A repo that
had these workflows before this change keeps `claude-review.yml` /
`claude.yml` (and the `CLAUDE_CODE_OAUTH_TOKEN` secret) under
`.github/workflows/` until someone deletes them by hand, and until
then they still fire on every human-authored PR. Check
`.github/workflows/` before treating a PR as unreviewed-except-magi:
if either file is still there, its comments are a real review, not
noise to ignore.

- **`magi review <branch> --merge none`** runs only the review +
  verification + gate half of magi's graph: nothing competes, no
  implementation, no judging, no vote. That is the mode for
  hand-written work. `magi run "<task>"` is the full competition, for
  work handed over whole. Both end at the same gate.
- **Always pass `--merge none` on a `magi review` you invoke by
  hand.** `[merge] mode` in config defaults to `"pr"` for the queue
  loop (`magi serve` / `magi web`) that drains `magi task add` —
  there, ending in an actual PR is the point. `magi review` run
  directly inherits that same config default when no `--merge` flag
  is given, which would open a PR nobody asked for. `--merge none`
  overrides it for that one invocation and leaves the branch for the
  operator to turn into a PR themselves.
- **Use immediate dispatch for hand-invoked reviews.** Run
  `magi review <branch> --merge none`, then promote its printed task
  ID with `magi task immediate <id>` from another shell if it is
  still queued. `magi review` itself files an urgent task rather
  than accepting an `--immediate` flag. If it has already started,
  leave it running. The owner authorizes immediate mode for these
  reviews: do not wait for the ordinary or urgent concurrency slots.
  Immediate dispatch neither interrupts existing workers nor bypasses
  repository coordination, quota, resource, or merge-approval gates.
- What the loop actually does: each reviewer gets its **own detached
  worktree pinned at the commit under review** (no reviewer can
  perturb the tree, and the fixer never races one); `verify.e2e` runs
  in the branch's worktree and its output is fed to the fixer;
  finding ids (`R2-1-3`) are assigned by magi, not by the agent, so
  the fixer's adoption report can be matched against them; the loop
  is bounded by `review_rounds`; `verify.gate` must exit 0 before any
  merge is attempted.
- **`magi.toml` is repo-owned, not kata-managed.** Point
  `verify.gate` at the exact command CI runs, so a local pass means a
  green PR, and point `verify.e2e` at the invocation that actually
  covers the repo — feature flags included. A gate that differs from
  CI turns a clean magi run into a red PR, which is the one failure
  this arrangement cannot absorb.
- **If you did not run magi, the change was not reviewed, and nothing
  will tell you.** Do not open a PR for a hand-written change before
  `magi review` comes back clean; if you must, say so in the PR body
  and say why. What does *not* count as a substitute: a green CI run
  (it compiles and tests, it does not review), and CodeRabbit's
  silence.
- **CodeRabbit stays installed and is not part of the gate.** It does
  not auto-review repositories under 10 stars — the common case here —
  so treat it as absent unless it posts. When it does post, its
  findings are a real review: address them, reply **in the inline
  thread** with an `@coderabbitai` mention (the review-comment
  *replies* endpoint,
  `gh api repos/<owner>/<repo>/pulls/<N>/comments/<id>/replies -f body=…`),
  and reply even when declining — say why, because a silent skip
  reads as overlooked. A "review limit reached" quota notice carries
  no findings and counts as quiet; re-trigger with
  `@coderabbitai review` when the quota refills if you want a real
  pass.
- **Read the report, not the exit status.** A reviewer seat that
  times out is logged as `WARN agent timed out seat=review-2` and
  then summarised as "raised 0 finding(s)" — indistinguishable from a
  genuinely clean pass in both the summary and `magi stats`. Check
  for timeouts before believing a clean round: a round where half the
  panel never answered is not a clean round.
- **Review artifacts stay local.** magi comments on a pull request
  only when it *stops* landing one. Findings, the fixer's adoption
  report and reviewer precision live in the run directory
  (`magi show`, `magi stats`). When the PR needs a record — a
  non-obvious fix, a finding declined with an argument — paste that
  part into the PR body or a comment yourself.
- With `merge = "pr"`, magi opens the pull request and keeps going:
  watches the checks, reads the review comments (human and bot), runs
  a bounded fix round when either is unhappy, pushes, and asks before
  merging. `land_approval` is on by default and **silence is a
  hold** — nothing merges unanswered. `magi answer` (or the web UI)
  is where it asks. Out of rounds leaves the PR open with a comment
  saying what still fails; `checks: unknown` never merges.
- **Merge gate**: magi's gate green — or CI green for a change magi
  never touched — **and** every review that did post resolved (a
  leftover `claude-review.yml`, CodeRabbit, a human) **and** the
  owner's explicit approval. The irreversible step stays a human
  decision.
- **No review-monitoring poll loop for bots this layer no longer
  ships.** The old loop existed to wait on them. Where a repo still
  has `claude-review.yml` (see above) the old cadence still applies
  until it is deleted; otherwise, after opening a PR wait for CI and
  report the wait state to the owner. When magi is landing the PR
  (`land = true`), magi does the watching.
- Bot-authored PRs (Renovate / Dependabot) need no review pass at
  all: CI green + owner approval.
- **Version-bump-only PRs** — a single `chore/release-vX.Y.Z` branch
  whose entire diff is `[workspace.package].version` /
  `[package].version` plus the matching inter-crate refs and the
  lockfile — likewise. There is nothing in a version bump for a
  reviewer to find, and the release pipeline downstream of merge
  (auto-tag → `release.yml`) is time-sensitive.

### Waiting for magi

A review can take an hour or more. Wait in the background instead of
polling `magi show` / `magi task show`:

- **`magi review` is its own wait.** Run it as a background job with no
  deadline and carry on: it follows the review to the end, prints the
  report and exits. Commit first; it reviews the branch, not
  uncommitted edits.
- **If that job dies or is cut off, do not start the review again.**
  The review goes on without it. Wait for the task ID it printed, then
  read the report with `magi show <run>`, using the `run` from the
  output. Needs magi >= 0.289.0; on an older one, check
  `magi task show <id>` every few minutes instead.

  ```sh
  magi task wait <id> --timeout 7200 --json
  ```

- **Use the same command after `magi task add --json`**, which returns
  at once. It only reads, so it can be stopped and repeated freely.

What `magi task wait` reports:

- **Branch on `status`, not on the exit code.** Every reported status
  exits 0, `timeout` included; an error means the task is unknown or
  its record unreadable.
  - `done`: finished, which is not a verdict. A review can end `done`
    with findings still open, so read the report; for filed work, read
    `pr_state` before calling it merged.
  - `held`, `decision`, `blocked`: it needs somebody. Report it to the
    owner; do not release the task or answer the decision for them.
    Until they act, another wait returns the same status at once.
  - `timeout`: the task goes on. Wait again; after repeated timeouts,
    look at `magi task show <id>`.
  - `outdated`: a newer magi rewrote the task. Wait again with that
    version; the old binary only returns `outdated` again at once.
  - `removed`: deleted while you waited.
- **Always pass `--timeout`.** A few rare holds never end a wait
  without one.
- **Not from inside a magi run.** Its seats are refused, because the
  wait would occupy the slot the awaited task needs.

### Worktree workflow

> **Before your FIRST edit to any file, run `renri add` — NEVER edit the
> main checkout.** Read-only inspection (Read / Grep / Glob) stays on the
> main checkout; the instant you intend to *change* a file, you must
> already be in a worktree. The trap that keeps catching agents: diving
> into a fix the moment the diagnosis lands and editing in place. A
> concurrent agent shares the main checkout — your in-place edits will
> clobber theirs or be clobbered, and in a jj-colocated repo a stray
> working-copy commit entangles unrelated WIP into your branch. If you
> slip and edit in the main checkout, capture the diff first (jj already
> snapshotted it into the working-copy commit, so `jj diff > patch`; for
> git, `git stash` or save a patch — if you got as far as committing on a
> branch, just push it). Then reset the main checkout to pristine main
> (`jj new main@origin`, or `git switch -`), `renri add` a worktree, and
> re-apply the captured diff there.

Use [`renri`](https://github.com/yukimemi/renri) for any
commit-bound change. From the main checkout:

```sh
renri add <branch-name> --from main@origin            # create a worktree (jj-first), off latest upstream main
renri --vcs git add <branch-name> --from origin/main  # force a git worktree, off latest upstream main
renri remove <branch-name> -y --non-interactive  # cleanup after merge (agent-safe; see note)
renri prune                        # GC stale worktrees
```

Read-only inspection can stay on the main checkout.

**Always pass `--from <upstream main>`** (`main@origin` for jj,
`origin/main` for git). Without it, `renri add` forks off the *cwd
worktree's current HEAD* — in a long-lived main checkout that often
lags upstream, so the PR later shows up CONFLICTING against a `main`
that had already moved (e.g. a refactor merged upstream before the
branch was cut), forcing a manual re-port of the whole change.
`renri add` does fetch first, but fetching only updates `main@origin`
— it never moves the checkout's HEAD, so an explicit `--from` is what
guarantees a fresh base.

**Agents / non-interactive shells:** `renri remove` prints a details
panel and waits for a confirmation prompt — without `-y` it **hangs**,
and `--non-interactive` *alone* errors asking for `-y`. Always pass
`-y`, and add `--non-interactive` so a mistyped/omitted name fails
instead of opening a fuzzy picker (the same picker-fallback applies to
`remove` / `cd` / `exec` with no name). Use `-f`/`--force` to remove a
worktree that still has uncommitted changes or conflicts. To sweep
every merged-PR worktree in one shot: `renri remove --merged -y`.

### kata-managed sections

Several files in this repo are managed by `kata apply` from the
[`yukimemi/pj-presets`](https://github.com/yukimemi/pj-presets)
templates — the bytes between `<!-- kata:*:begin -->` and
`<!-- kata:*:end -->` markers, plus the overwrite-always files
listed in `.kata/applied.toml`. **Editing those bytes locally
won't survive the next `kata apply`** — push the change to the
upstream template repo (`yukimemi/pj-base` / `yukimemi/pj-rust` /
…) instead.

The marker scopes are layered, one per applied layer:
`kata:agents:base:*` is this section, and each layer adds its own
(`kata:agents:rust:*`, `kata:agents:rust-cli:*`,
`kata:agents:pnpm:*`, `kata:agents:firebase:*`, …). Which ones apply
*here* is a grep away: `<!-- kata:` in this file.

### This project's own conventions

Everything a layer ships is generic by construction: it describes the
stack the template assumed, not what this repo grew into. **Bytes
outside every marker pair are yours and survive `kata apply`** — so
project-specific conventions belong in a section of their own, outside
the markers (conventionally at the end of the file; if a later layer
appends its block below yours, no matter — kata only ever rewrites
between its own markers). Same mechanism as the `.gitignore` /
`.gitattributes` blocks.

Write those conventions down there rather than leaving them in one
agent's head, in commit archaeology, or in a README the agent will not
read. What earns a line:

- **Any layer default that does not hold here.** A layer states its
  assumption flatly ("Hosting is the primary target", "these rules are
  a placeholder to replace"). When the project has diverged, say so and
  say why — the layer's text keeps asserting the opposite on every
  apply, and an agent that only reads the blocks will act on it.
- **Facts duplicated across files with no compiler in between** — an
  address or a path that appears in code *and* in a rules/config file
  that cannot import it, a timeout that has to stay inside another
  timeout. List every copy, so the next edit finds them all.
- **kata-shipped files this project deleted on purpose**, together with
  the `once_applied = true` line in `.kata/applied.toml` that keeps
  them deleted. Otherwise someone helpfully restores one.
- **Shapes the runtime forces but no tool checks** — an export form a
  platform requires, import specifiers that must (or must not) carry a
  file extension, a directory whose contents are reachable by URL.
- **Invariants that money or access rest on**, naming the file and line
  that actually enforces them.
- **Which language the code speaks versus what a user reads**, when the
  two differ.

A repo whose `AGENTS.md` is nothing but kata blocks is a repo where
every agent re-derives all of that from scratch — and gets the layer
defaults wrong the same way each time.
<!-- kata:agents:base:end -->
<!-- kata:agents:pnpm:begin -->
## pnpm / TypeScript layer (kata: pj-pnpm)

This block is owned by `yukimemi/pj-pnpm` and re-applied on every
`kata apply`. Edits go upstream to the template, not to this file.

### Package manager

- **pnpm only.** `pnpm-lock.yaml` is the source of truth.
  `package-lock.json` / `yarn.lock` must not appear.
- `packageManager` in `package.json` pins the major.
- CI uses `pnpm install --frozen-lockfile`. Local dev does not —
  developers add deps with `pnpm add` / `pnpm add -D`.

### Scripts

- `pnpm dev` — start the dev server.
- `pnpm build` — `tsc -b && vite build` (or framework equivalent).
- `pnpm lint` — ESLint on the whole tree.
- `pnpm test` — Vitest run-once. `pnpm test:watch` for the loop.

### CI

- `.github/workflows/ci.yml` is kata-managed, rendered from this
  layer's `ci.yml.tera`. Local edits are reverted on the next
  `kata apply` — push fixes upstream, and put project-specific CI in
  a separate workflow file.
- One job, `check`, on `ubuntu-latest`: `pnpm install
  --frozen-lockfile` → `pnpm lint` → `pnpm build` → `pnpm test`.
  There is no separate `tsc -b` step because `build` already starts
  with one; running the bundler too is what catches an import or a
  `vite.config.ts` that type-checks but cannot be built.
- Triggers are `pull_request`, `push` to `main`, and
  `workflow_dispatch`. Concurrent runs on the same ref are cancelled.
- **`check` is the status check to require for merge.** Add it to
  `main`'s branch protection. With nothing required a PR is mergeable
  the moment it opens, so an automated PR (`kata apply`, Renovate)
  can land unreviewed — and GitHub refuses to arm auto-merge on an
  already-mergeable PR, so the arming step in pj-base's
  `kata-apply.yml` has nothing to wait on either.
- Action versions are pins in `.kata/vars.toml` —
  `actions.pnpm_action_setup` and `actions.setup_node` from this
  layer, `actions.checkout` from pj-base. Never write a version into
  the workflow. The `# renovate:` annotations that make the two pnpm
  pins bumpable live upstream in `vars.pnpm.toml`, not in the merged
  copy here, so a newer pin arrives via
  `kata apply --reseed .kata/vars.toml`.
- pnpm itself is set up with no `version:` input: `packageManager` in
  `package.json` is the only place the pnpm version is declared, and
  supplying both makes `pnpm/action-setup` fail with "Multiple
  versions of pnpm specified" as soon as they drift.

### TypeScript

- Project-references layout: root `tsconfig.json` references
  `tsconfig.app.json` (browser/runtime code) and
  `tsconfig.node.json` (Vite config and any node-side scripts).
- `noEmit: true` everywhere — `tsc -b` is type-check-only; the
  bundler emits.

### .env / secrets

- Never commit `.env`. `.env.example` is the documented surface.
- Vite-exposed vars must be prefixed `VITE_` to be readable from
  browser code; anything without that prefix is server-only.
<!-- kata:agents:pnpm:end -->
<!-- kata:agents:react-web:begin -->
## Vite + React + Tailwind layer (kata: pj-react-web)

This block is owned by `yukimemi/pj-react-web` and re-applied on
every `kata apply`. Edits go upstream to the template, not to
this file.

### Stack

- **Vite** as the dev server / bundler.
- **React 19** with the `react-jsx` runtime (no `import React`).
- **TypeScript** project-references via the `pj-pnpm` root
  `tsconfig.json` → `tsconfig.app.json` (browser) +
  `tsconfig.node.json` (vite config / scripts).
- **Tailwind v4** via `@tailwindcss/postcss` (no autoprefixer:
  v4 handles vendor prefixes itself).
- **ESLint flat config** with `@eslint/js` recommended,
  `typescript-eslint` recommended, `eslint-plugin-react-hooks`,
  `eslint-plugin-react-refresh` (vite preset).
- **Vitest** for tests (`pnpm test` / `pnpm test:watch`).

### Dev server reachability

`vite.config.ts` is `when = "once"` (consumer territory — see
`template.toml` for why), so the starter we ship is just a
seed. The seed sets `server.host = true` and allows `.ts.net`,
`.local`, and `localhost` so Tailscale and LAN previews work
out of the box.

**Convention for every PJ on this layer**: keep the Tailscale
allowlist in `server.allowedHosts`. Even if you rewrite
`vite.config.ts` for plugins (VitePWA, Sentry, …), preserve at
minimum:

```ts
server: {
  host: true,
  allowedHosts: [".ts.net", ".local", "localhost"],
},
```

Without it the dev server rejects Tailscale / mDNS hosts with
"Blocked request" and remote previews silently break. There's
no automated guard for this since the file is consumer-owned —
treat it as a checklist item when touching `vite.config.ts`.

### Tailwind

- `tailwind.config.js` is `when = "once"` — per-project theme
  extensions (custom colours, fontFamily, keyframes) survive
  `kata apply`.
- The shared baseline only sets `content` so Tailwind picks up
  `index.html` and `src/**/*.{ts,tsx}`. Add fonts / colours /
  shadows to the project's own copy.
- `src/index.css` loads it with `@config "../tailwind.config.js";`
  after `@import "tailwindcss";`. A project may move its theme into
  a CSS `@theme` block instead and drop the `@config` line.

### `src/` skeleton

- `main.tsx`, `App.tsx`, `index.css`, `vite-env.d.ts` are all
  `when = "once"` placeholders — they boot a working "Hello"
  page after init and are otherwise free for the project to
  rewrite.

### Required deps

The framework layer doesn't ship a populated `package.json` (the
`pj-pnpm` layer ships an empty-deps scaffold instead). After
`kata init`, run:

```sh
pnpm add react react-dom
pnpm add -D vite @vitejs/plugin-react typescript \
  @types/react @types/react-dom @types/node \
  tailwindcss @tailwindcss/postcss postcss \
  eslint typescript-eslint @eslint/js globals \
  eslint-plugin-react-hooks eslint-plugin-react-refresh \
  vitest
```

Pin majors to whatever the `kakeizu` reference project is using
when starting a new repo.
<!-- kata:agents:react-web:end -->
<!-- kata:agents:firebase:begin -->
## Firebase + Vercel layer (kata: pj-firebase)

This block is owned by `yukimemi/pj-firebase` and re-applied on
every `kata apply`. Edits go upstream to the template, not to
this file.

### Deploy target: pick one, then write the choice down

This layer ships both halves — `firebase.json` for Firebase
Hosting, `vercel.json` for Vercel — because which one a project
ends up on depends on something the template cannot see: whether
the app is static.

- **Static front end, Firebase for data.** Firebase Hosting is
  the target (`firebase deploy --only hosting` locally, or the
  `Deploy to Firebase Hosting` workflow from `main`), and Vercel
  runs in parallel as a same-stack mirror so PR previews work out
  of the box. Keep `vercel.json` and `firebase.json`'s
  rewrites/headers in sync — both should rewrite `**` →
  `/index.html` for SPA routing and emit
  `Cross-Origin-Opener-Policy: same-origin-allow-popups`
  (Firebase Auth popup needs this).
- **Any server-side code — an `api/` directory of Vercel
  Functions, Next.js route handlers, an LLM call whose key must
  not reach the browser — makes Vercel the only target that runs
  the whole app.** Hosting serves static files; it cannot execute
  a function, so a Hosting deploy publishes a UI whose every
  server route fails. That is a fork in the road, not a
  preference: once such a route exists the Hosting path is dead.

On the Vercel-only path, make the choice stick rather than leave
two half-live pipelines:

- Delete `.github/workflows/deploy.yml`; the
  `once_applied = true` entry it leaves in `.kata/applied.toml`
  is what stops the next `kata apply` re-creating it.
- Keep `firebase.json` / `.firebaserc` anyway — rules deploys
  still need them (`firebase deploy --only
  firestore:rules,storage`), Hosting config or not.
- Put the env in the Vercel project (`vercel env ls`). The
  GitHub secrets listed below feed the Hosting workflow only.
- Record it in the project's own section, below the last
  `kata:*:end`. This block goes on offering Hosting as an option
  on every apply; the project section is where the answer lives.

### Server routes on Vercel

Only relevant on the Vercel path. The first two fail in ways that
do not resemble their cause:

- **Match the export form to what the runtime does with it.** The
  Node runtime accepts three shapes, and one is a trap in a
  codebase built on Web `Response`: a bare
  `export default function handler(req, res)` is the *legacy Node
  handler*, whose return value is discarded — build a `Response`
  inside it and the client receives nothing. The Web-standard
  shapes are named method exports (`export const POST = …`,
  `export function GET(request)`) and a default export of an
  object carrying a `fetch` method
  (`export default { fetch(request) { … } }`). Prefer the method
  exports: one file, one route, one verb per export.
- **Under `"type": "module"`, relative specifiers in function code
  carry `.js`** — `./_lib/http.js`, `../../shared/foo.js`, even
  though the file on disk is `.ts`. That is the shape this stack
  produces: the pnpm layer's `package.json` is ESM, and standalone
  `api/*.ts` functions are transpiled per file rather than
  bundled, so Node's ESM loader resolves the specifier verbatim
  and refuses an extensionless one
  (production-only `ERR_MODULE_NOT_FOUND`). Browser code under
  `src/` stays extensionless because Vite bundles it, so one repo
  runs both conventions. Framework route handlers that go through
  a real bundler (Next.js) are exempt — check which side a route
  is on before copying either rule.
- A dev-time Vite plugin that mounts `api/` on the dev server is
  worth its ~100 lines: `pnpm dev` becomes the whole app and the
  Vercel CLI leaves the local loop. Note that it also masks both
  mistakes above, since Vite bundles and invokes the handler
  directly.
- **`vercel.json` is co-owned, and the SPA rewrite is the half
  that bites.** kata syncs `$schema`, `buildCommand`,
  `outputDirectory`, `framework`, `rewrites` and `headers`
  (`merge-json`, so only those keys). The shipped rewrite
  excludes the whole `/api` boundary —
  `/((?!api(?:/|$)).*)` — because a catch-all answers every
  function route with `index.html`: a green deploy whose whole
  API is gone. `regions`, `functions` (a
  `maxDuration` raised for slow LLM calls, say) and anything
  else the project adds are the project's, and survive applies.

### Rules

- `firestore.rules` and `storage.rules` ship a permissive
  signed-in-only baseline. Replace with the project's real
  schema before shipping. Verified-email is required at the
  baseline so Google sign-in's pre-verification flow is the
  default.
- Both files are `when = "once"`, so kata never writes them
  again. Once replaced they **are** the app's access control:
  read a diff against them as a security change, and never
  "restore the baseline" on the strength of the paragraph above
  still describing one.
- Push rules with `firebase deploy --only firestore:rules,storage`
  (or via a project-side `scripts/deploy-rules.ts` helper —
  kakeizu has one as a reference).

#### Cross-service rules IAM (one-time per project)

If `storage.rules` calls `firestore.get(...)` / `firestore.exists(...)`
to gate Storage on Firestore data, the Firebase Storage service
agent needs `roles/firebaserules.firestoreServiceAgent`. The
Firebase Console grants this automatically on first Publish of
such a rule, but the REST API / CLI deploy paths (this stack
uses CI + a local `scripts/deploy-rules.ts`) do **not** trigger
the prompt. Without it every cross-service call returns null and
rules silently 403, with no useful logs anywhere.

Grant once per project (after enabling Firebase Storage):

```sh
gcloud projects add-iam-policy-binding <PROJECT_ID> \
  --member="serviceAccount:service-<PROJECT_NUMBER>@gcp-sa-firebasestorage.iam.gserviceaccount.com" \
  --role="roles/firebaserules.firestoreServiceAgent"
```

Then re-deploy the storage ruleset (IAM doesn't apply
retroactively to a live ruleset; you need a fresh release).
Allow ~1–2 min for IAM propagation before testing.

### Env wiring

- `.env.example` documents the `VITE_FIREBASE_*` surface. Copy
  to `.env`, fill in from the Firebase console.
- The Hosting deploy workflow rewrites `.env` from secrets at
  build time (Vite inlines envs at compile time, so the build
  container needs them, not the runtime).
- GitHub secrets required **on the Hosting path**:
  - `FIREBASE_SERVICE_ACCOUNT` — JSON for a service account
    with the `Firebase Hosting Admin` role.
  - `VITE_FIREBASE_*` — one secret per `.env.example` entry.
- On the Vercel-only path neither is needed: the same names go in
  the Vercel project's environment variables, and server-side
  keys stay **un-prefixed** so they never reach the bundle.
  `VITE_FIREBASE_*` are public by design — the rules are the
  protection, not the obscurity of those values.

The `projectId` note below points at `deploy.yml`; on the
Vercel-only path that file is gone and the project id lives in
`.firebaserc` plus whatever the app reads at runtime.

### projectId

`firebase.json` is Tera-rendered with `{{ project.name }}` for
the hosting `site` field, but the **Firebase project ID** is a
separate thing (often a different string with a random suffix).
Replace `REPLACE_ME_FIREBASE_PROJECT_ID` in
`.github/workflows/deploy.yml` with the actual project ID before
the first deploy.

### Authorized domains

Firebase Auth's authorized-domains list is what makes
`localhost`, `*.ts.net` (Tailscale), and `*.local` (mDNS)
work for sign-in popups. Update via the Identity Toolkit REST
API (`X-Goog-User-Project: <project-id>` header required) — the
UI doesn't expose Tailscale-style hosts cleanly. See the
`reference_firebase_authorized_domains_via_gcloud` memory for
the exact PATCH call.
<!-- kata:agents:firebase:end -->

## tsumiki specifics

Everything above this heading is owned by the `kata` templates and is rewritten
by `kata apply`. Everything below survives template updates — put
project knowledge here, not upstream.

### What this is

A family chore / achievement / pocket-money PWA. Read `docs/DESIGN.md` before
changing anything structural: it is the authoritative spec for the Firestore
collections, the role matrix, the invite flow, every write flow, the screen map,
the colour-slot semantics and the effect catalog.

### Deployment is Vercel, not Firebase Hosting

The `pj-firebase` template ships a Firebase Hosting deploy workflow. It was
deleted. Production is Vercel (`hnd1`, see `vercel.json`). `firebase.json` is
kept only so `firebase deploy --only firestore:rules,storage,firestore:indexes`
works, and its `hosting` block is vestigial. Keep the SPA rewrite and the
`Cross-Origin-Opener-Policy: same-origin-allow-popups` header in step between
`vercel.json` and `firebase.json` — Firebase Auth's sign-in popup needs the
latter.

### Layering, enforced by review

- `firebase/firestore` may be imported by `src/data/*` and `src/lib/firebase.ts`
  only. A screen or component that reaches past `src/data` is a bug even if it
  compiles.
- Every subscription returns `Live<T> = { data, loading, error }` and goes
  through `useLiveDocs` / `useLiveDoc` in `src/data/live.ts`, which skips
  `hasPendingWrites` snapshots so a multi-document batch never renders half
  applied.
- Every write from a screen goes through `useAction().run(...)`
  (`src/screens/useAction.ts`), which owns the busy flag, the Japanese error
  message and the failure shake.

### Firestore rules: queries must constrain what the rules read

Firestore evaluates a `list` rule against the *query's own filters*, not against
documents it has not fetched. Any field a rule reads must be pinned by an
equality in the query, or the read is denied even when the result set is empty.

This bit us once already: `useComments` filtered only on `entryId` while the
rule reads `resource.data.householdId`, so every thread failed with
`Property householdId is undefined on object`. The fix was to add
`where("householdId","==",householdId)`. Any new flat collection query needs the
same treatment.

### Signup is self-serve; there is no allowlist

Any verified Google account may create a household, and that *is* the signup
step. The household document is the only membership boundary — every rule for
every collection resolves to one `get()` of it, so a signed-in stranger reaches
nothing until they create a family or claim an invite.

There used to be a second gate: `config/access.allowedEmails` (plus
`config/accessGrants`, its reverse index) had to list an address before any
write was allowed, and the first user was seeded by hand. It is gone. Two
things it left behind, both deliberate:

- `match /config/{document=**}` denies everything rather than being deleted.
  Documents from that era are still in production and must not become readable
  if someone later adds a permissive `config` rule.
- `users/{uid}` is readable **only by its owner**. Nothing reads anyone else's
  (member lists come from the denormalised `Household.memberInfo`), and with
  open signup a `isSignedIn()` read rule there would hand every address in the
  database to anyone who makes an account. Do not loosen it without moving that
  data somewhere it belongs.

Nothing in the rules limits *how often* a signed-in user may write, and
nothing can — rules see one request at a time. App Check (reCAPTCHA
Enterprise, wired in `src/lib/firebase.ts`) is what covers that gap, and
only for automated abuse: it cannot stop a person creating households by
hand.

**Enterprise, not the classic v3 provider.** The Firebase console marks
classic reCAPTCHA deprecated and asks for a secret key; the current
key-creation flow issues Cloud-managed Enterprise keys, which have no
secret. `ReCaptchaV3Provider` is therefore not an option here however much
the docs still mention it — the key simply cannot be obtained.

**The token TTL is the cost dial.** Enterprise bills per assessment beyond
10,000/month, and an assessment happens only when the App Check token is
minted — so the TTL *is* the billing interval. It is set to 1 day in the
console. At the console's 1-hour default a single device burns >700
assessments a month and the free tier is gone at about a dozen devices.
Shortening it is a billing decision, not just a security one.

Two more things that are easy to get wrong:

- **It initialises inside `ensureApp()`, not at the entry point.** App Check
  has to be started between `initializeApp()` and the first call into any
  Firebase service. Every service getter in that file is lazy, so
  `ensureApp()` is the only place with that guarantee.
- **Code alone does nothing.** Enforcement is a Firebase console setting per
  service. Until it is switched on, an unattested request is served normally
  — which is deliberate: turn it on only after the App Check metrics show
  verified traffic, or you lock out everyone still holding an older bundle.

`scripts/*` are unaffected either way: they use the Firestore REST API with a
gcloud token, which bypasses rules and App Check both.

### Billing has three guards, and the innermost one takes the app down

Blaze has no built-in ceiling, so the guards are explicit. Outermost is a
¥1,000/month budget with 50/90/100% alerts; then a 300/day cap on
reCAPTCHA `CreateAssessmentRequests`; then `functions/billing-guard`, a
Cloud Function on the budget's Pub/Sub topic that unlinks the billing
account at 100%.

- **The quota cap is also a DoS surface.** Burn the day's 300 assessments
  and, with App Check enforced, nobody can mint a token — legitimate users
  included. It is set where it is because 300/day keeps the month inside
  reCAPTCHA's free 10,000; raising it trades billing exposure for
  availability, and both directions are real.
- **billing-guard is deployed by hand**, from the command in README. There
  is no CI for it on purpose: a pipeline for something touched once a year
  rots unnoticed, and this is the piece that must work the one time it runs.
- **Its service account holds `roles/billing.projectManager` on the
  project, not `roles/billing.admin` on the billing account.** Most guides
  grant the latter; it would let this function detach billing from every
  other project too. Unlinking needs only the former.
- **The destructive path is untested by design** — testing it means taking
  production down. What is exercised is the quiet path (cost < budget).
- **A successful deploy does not mean a working trigger.** Three IAM
  bindings sit on the delivery path (Pub/Sub's service agent needs
  `roles/iam.serviceAccountTokenCreator`; the runtime SA needs
  `roles/run.invoker` on the Cloud Run service, whose policy starts empty,
  and `roles/eventarc.eventReceiver` on the project). Without them the
  deploy still reports ACTIVE and every message is silently dropped —
  `gcloud functions deploy` warns about exactly one of the three and exits
  0. This is how the first deploy here shipped a kill switch that could
  never fire. Always publish a test notification and read the logs after
  deploying; the commands are in README.

### Cross-file invariants

| Invariant | Lives in |
| --- | --- |
| Emulator ports | `firebase.json` `emulators` + the constants in `src/lib/firebase.ts` |
| Entry / balance / festivalDraw document ids | `src/lib/ids.ts` + `scripts/recalc-balances.ts` + `firestore.rules` |
| Festival multiplier range (`2..5`) | `src/lib/festival.ts` (`FESTIVAL_MULTIPLIER_MIN`/`MAX`, zod schemas) + `firestore.rules` (`isValidFestivalMultiplier`, `isTaskFestivalValid`, `festivalDraws` create) |
| `encodeEmailKey` (`.` → `%2E`) | `src/lib/ids.ts` + the `pendingRoleForSelf()` helper in `firestore.rules` |
| Emails are stored lowercased | `src/data/invites.ts`, `src/components/InviteForm.tsx`, `firestore.rules` (`userEmail()`) |
| Composite indexes | `firestore.indexes.json` — add one whenever a query gains an `orderBy` beside a `where` |
| The fixed preview hostname | Firebase authorized domains (console) + the `vercel alias set` line under *Vercel previews and Firebase authorized domains* below |
| `Household.plan` / `taskCount` | `src/types.ts`, `firestore.rules` (`isPro`, `isPlanImmutable`, `isTaskCountUpdate`), `storage.rules` (`isPro`), `src/data/tasks.ts`, `scripts/set-plan.ts`, `scripts/recalc-task-counts.ts` |
| Admin email allowlist | `src/lib/admin.ts` (`isAdminEmail`) + `firestore.rules` (`isAdmin()`) — two hand-written lists, not one source; edit both and `pnpm rules:deploy` |
| The free-plan task cap (`30`) | `firestore.rules` (`taskCount < 30` on `tasks` create), `src/components/TaskEditor.tsx` (`atCap`), `src/screens/SettingsScreen.tsx` (the "30こまで" copy) — no shared constant, so a future change to the number must touch all three |
| Free-tier ad gating | `src/components/FreeTierAd.tsx` (`plan !== "pro"` check), `src/screens/SettingsScreen.tsx` (mounted only inside the `isParent` branch), `.env.example` (`VITE_ADSENSE_CLIENT` / `VITE_ADSENSE_SLOT`) — see #36 |
| Public routes (`/about`, `/privacy`) | `src/App.tsx` (mounted as siblings of the `/*` `AuthedApp` route, outside `AuthProvider`/`RequireAuth`) — must never gain a Firebase/household dependency, or a signed-out visitor (and any crawler) breaks |
| `docs/terms.md` / `docs/privacy.md` markdown shape | Both parsed by `src/lib/markdownBlocks.ts` (`##` headings, `-` bullets, blank-line paragraphs only — no bold, no links) and rendered by `src/components/MarkdownBlocks.tsx`; `TermsScreen.tsx` and `PrivacyScreen.tsx` are the only two readers |

### Coins

The `ledger` collection is append-only (rules forbid update, and only the owner
may delete, which is what makes the household cascade possible). `balances` is a
cache written in the same `writeBatch` as the ledger row; if it ever drifts,
`scripts/recalc-balances.ts` rebuilds it from the ledger. `Balance.earned` is a
lifetime total: it goes down only when a completion is undone, never on a spend.

### Plan (free / pro)

`households/{id}.plan` is `"free" | "pro"`, absent meaning free. Two facts
that only hold here, not anywhere the code says them explicitly:

- **The client can never write `plan`.** `firestore.rules`' `isOwner`
  branch on `households` update otherwise lets an owner write any field —
  `isPlanImmutable` closes that specific hole. The only path that moves it
  is `scripts/set-plan.ts`, which hits the Firestore REST API with a gcloud
  token (same trick as `scripts/deploy-rules.ts`) and so never goes through
  the rules at all.
- **The 30-task free cap (`households/{id}.taskCount`) is a soft gate, on
  purpose.** `firestore.rules` can only require the counter move by ±1 in
  the same write as a task create/delete (`isTaskCountUpdate`); it cannot
  require that a task create *always* comes with a counter bump, because
  rules cannot enforce atomicity across two documents. A client that skips
  `src/data/tasks.ts`'s `writeBatch` and creates a task directly breaks the
  cap. App Check raises the bar (real app origin, real browser, no
  automation) but does not close it. This is accepted until someone actually
  pays for pro — see issue #35 for the plan to harden it with a `tasks`
  onCreate Cloud Function next to `functions/billing-guard`.
- `taskCount` is a cache, like `balances`: rebuild it with
  `scripts/recalc-task-counts.ts` rather than trusting it as truth.

### Admin (`/admin`)

A hand-maintained email allowlist, not a role — it sits above every
household, unlike `owner`/`parent`/`child` which are all scoped to one.
`src/lib/admin.ts`'s `isAdminEmail` and `firestore.rules`' `isAdmin()` are
two separate lists that must be kept in step by hand (rules cannot import
TypeScript); adding a name means editing both and running `pnpm
rules:deploy`.

`isAdmin()` only widens the `households` `allow read` rule — nothing else.
`AdminScreen` (`/admin`, linked from `SettingsScreen` only for an admin
email) lists what that document holds: name, plan, task count, member count,
created date. It deliberately cannot reach `entries`, `comments`, or
anything else a member wrote — extending admin to another collection means
adding `isAdmin()` to that collection's own rule, a decision to make
explicitly each time, not something that falls out of the household grant.

This does not, and cannot, restrict whoever holds IAM access to the
underlying GCP project — the Firebase/Firestore console and the Admin SDK
both bypass `firestore.rules` entirely. The allowlist governs the app's own
client-facing surface, not infrastructure access.

### Terms of service (`TermsGate`)

`docs/terms.md` is the source text, rendered by `src/screens/TermsScreen.tsx`
via a tiny hand-rolled parser (`##` headings, `- ` bullets, blank-line
paragraphs) — not a markdown library, since the document never needs
anything past that shape. `src/auth/TermsGate.tsx` sits between
`RequireAuth` and `HouseholdProvider`: it blocks *every* signed-in user,
new or returning, until `UserDoc.termsVersion` (`src/data/users.ts`
`acceptTerms`) matches `CURRENT_TERMS_VERSION` (`src/lib/terms.ts`).

**Bumping `CURRENT_TERMS_VERSION` re-blocks every existing user on their
next load**, not just new sign-ups — that is the whole mechanism for asking
an existing family to re-consent after a substantive change. Bump it only
when `docs/terms.md` changes in a way that needs fresh consent, not for a
wording fix. The gate is account-level, not household-level, so it renders
before `HouseholdProvider` and works for an admin or a brand-new user who
has no household yet.

### Design language

One colour axis with three values (`hiru` / `yoru` / `matsuri`) on
`documentElement.dataset.theme`, and a separate motion axis
(`data-motion="full" | "calm"`). Colour slots carry fixed meaning and nothing
else. Shadows and glows are written `calc(Npx * var(--glow))`; no raw hex or
rgba outside the `:root` blocks in `src/index.css`.

Any new effect must be dead under all three of: `data-motion="calm"`,
`prefers-reduced-motion: reduce`, and a `--fx` of 0 — and must leave nothing
frozen on screen when it is stopped. `EffectsProvider` reads the resolved `--fx`
and declines before mounting a node, so components never check reduced motion
themselves.

### Language

Anything a user reads is Japanese, written for a family that includes young
children: short, kind, kana-leaning, no jargon. Code, identifiers, comments,
commit messages and PR text are English. Comments explain why, not what.

### Vercel previews and Firebase authorized domains

Firebase Auth refuses to sign anyone in from a hostname that is not on the
project's authorized-domains list, and that list takes exact hostnames — the
two production aliases are on it as two separate entries, which is what
proves there is no wildcard or parent-domain matching to lean on. Vercel
gives every branch its own preview hostname, so previews and that list are
structurally at odds: a fresh branch is a fresh hostname nobody authorized.

The way out is one hostname that never changes:

```sh
vercel alias set <deployment-url> tsumiki-preview.vercel.app
```

`tsumiki-preview.vercel.app` is already on the authorized-domains list.
Re-point it at whichever deployment you want to test and sign-in works —
**never add a per-branch preview hostname to Firebase**, or the list grows a
dead entry per merged branch and every entry is a domain allowed to start an
auth flow for this project.

Two things that look like this problem and are not:

- **A preview 302s to `vercel.com/sso-api`.** That is Vercel Deployment
  Protection, which sits in front of the app and has nothing to do with
  Firebase. A browser signed in to Vercel passes it without noticing; `curl`
  and a phone that has never seen Vercel do not. Do not diagnose an auth
  failure from a `curl` that never reached the app.
- **Proxying `/__/auth/**` to the Firebase auth domain.** That trick is for
  third-party-cookie breakage in `signInWithRedirect`. It does not lift the
  authorized-domain requirement, so it is not a substitute for the alias.
  (The `navigateFallbackDenylist` entry for `/__/auth` in `vite.config.ts`
  exists so the service worker never answers that path from cache, which is
  a different concern again.)

### What actually reviews a PR here

The kata block above describes a PR passing under two review bots. Only one
of them runs:

- **CodeRabbit does not review this repo automatically** — its OSS plan skips
  repositories under 10 stars. The "🔍 Trigger review" checkbox on its comment
  is consumed when ticked (the box resets) without producing a review, so
  treat CodeRabbit the way the rate-limit exception says to: it has posted no
  findings, there is nothing to address, and it is not a merge blocker.
- **claude-review needs `CLAUDE_CODE_OAUTH_TOKEN` as a repository secret.**
  Installing the Claude GitHub App account-wide is a different layer and does
  not supply it: Actions secrets exist at repo, environment and organization
  scope only, and `yukimemi` is a personal account, so there is no shared
  scope to inherit from. Every new repo needs its own `gh secret set`. The
  token expires, and the job fails in about four seconds when it is missing
  or dead — a fast red `review` is a credentials problem, not a review that
  found something.

Which leaves Claude's review plus `ci` as the real gate, and the owner's
approval on top of it.
