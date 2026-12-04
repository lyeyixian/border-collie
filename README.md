# border-collie

An orchestration loop that implements a set of tracer-bullet tickets with a fleet of Claude Code agents — respecting blocking dependencies, dispatching one fresh-context worker per ticket, until every ticket is merged and closed.

Like its namesake, it herds: the orchestrator watches for dispatchable tickets (open, unclaimed, all blockers closed), claims them by label, spawns isolated workers in git worktrees, and rounds up their pull requests for a human to merge.

## Status

Active development stopped in September 2026, at version 0.6.0 on npm. The project ran its own fleet on itself. In this repository, Workers opened 58 of the 74 merged pull requests, and 111 issues are closed. The design decisions are in [`docs/adr/`](docs/adr), nine in total. [docs/handoff-ticket-fleet-orchestrator.md](docs/handoff-ticket-fleet-orchestrator.md) has the design context the project started from.

## The loop

```
while open tickets remain:
  dispatchable = open ∧ unassigned ∧ unclaimed ∧ ready-for-agent ∧ all blockers closed
  for each dispatchable ticket (up to concurrency cap):
    claim (label) → spawn isolated worker (fresh context, own git worktree/branch)
    worker: implement the ticket → push branch → open draft PR linking the ticket
  wait for PRs to merge; on merge → close ticket → recompute the dispatchable set
```

## Install

border-collie targets your own repositories and your own Tickets — see [triage labels](docs/agents/triage-labels.md) for what applying `ready-for-agent` asserts about trusting a Ticket's text to an autonomous agent with write access to the repository. Don't point it at a repository that accepts issues or pull requests from strangers.

Requires Node >=24.

```
npx border-collie <tick|run>
```

or install it globally:

```
npm install -g border-collie
```

To run the fleet in GitHub Actions instead of on your own machine, scaffold the workflows into your target repository:

```
npx border-collie init
```

This writes `.github/workflows/border-collie-tick.yml` (the Orchestrator, which also runs Conflict and Refinement Workers inline) and `.github/workflows/border-collie-worker.yml` (one job per dispatched Worker), vendors the skills a Worker session invokes under `.claude/skills` along with the agent docs those skills read — never overwriting a file already there unless `--force` is passed — appends a `.border-collie/` entry to the repository's `.gitignore` (creating the file if there is none) so the fleet's own run logs never show up in your diffs, creates the tracker labels the loop reads and writes (`ready-for-agent`, `ready-for-human`, `border-collie:claimed`, `border-collie:operator-steered`), leaving any that already exist exactly as they are, then prints a checklist of the secrets and the minimum GitHub App permissions to supply before the first run (see "Continuous operation" below). Credentials come from a GitHub App you create and install yourself; border-collie hosts no shared service or webhook.

The skills are part of the scaffold because a Worker session invokes one by name. They used to be installed inside each Worker job from a plugin marketplace, which is a floating install on an unattended fleet — the very thing the pinned CLI install exists to prevent, since an upstream change lands in a sleeping fleet overnight. `init` writes the whole closure the Worker's `/implement` reaches instead, byte-identical to its upstream source (`docs/adr/0008-vendor-worker-skills-not-install-at-run-time.md`). Once written they are your repository's: edit them, add your own, delete what you don't want, and a re-run leaves every one of them alone. Only the `implement` skill's name is load-bearing — the Worker prompt invokes it by that name with no fallback.

The labels are part of the scaffold because the Orchestrator writes them: a repo with every credential in place but no `border-collie:claimed` label fails at the first Claim of its first Tick. If `init` cannot reach the tracker — no `gh` on the PATH, no remote yet, an unauthenticated shell — the workflow files are still written, and the labels are reported with the `gh label create` commands to run by hand.

`init` finishes by running `declare` (below) against the repository, so onboarding a fresh repository stays one command.

## Declaring a verify contract

```
npx border-collie declare
```

`declare` produces a repository's verify contract instead of you writing one by hand: it runs an Onboarding Worker — a fresh-context Claude Code session, run directly against the repository in your current working directory, with no worktree, no branch, and no pull request — that works out which commands the repository already has for building, linting, type-checking, and testing, runs each one once, and writes `WORKFLOW.md` declaring only the commands that already exist and already passed. `declare` declares, it never authors: a command that fails, or one that doesn't exist, is left out, and a repository where nothing qualifies gets an empty contract rather than an invented one. The contract lands uncommitted in the working tree for you to review as a diff, the same review surface `git diff` already gives you.

**`declare` executes arbitrary commands from the repository to find out what passes — the same trust boundary `ready-for-agent` already asserts.** Don't run it, any more than you'd run `tick`, against a repository whose contents you don't already trust.

Once written, `WORKFLOW.md`'s `verify:` commands are run by every Worker after its own session ends (CONTEXT.md "Worker"), and their pass/fail is carried in the Worker's outcome as a fact the next Tick reads back — this rung gates nothing on it; the floor belongs to auto-merge. Re-run `declare` by hand whenever the repository's own commands change; `init` runs it once, as its final step, but re-scaffolding (`init --force`) and re-declaring stay separate operations with different cadences.

## Release process

Releases are tag-driven (see `.github/workflows/release.yml`):

1. Bump the version and tag it: `npm version <patch|minor|major>`.
2. Push the tag: `git push --follow-tags`.
3. Pushing a `v*` tag runs the release workflow: the same lint/typecheck/test/build/smoke gates as CI, a guard that the tag matches `package.json`'s version, a publish to npm over OIDC trusted publishing (no npm token stored in the repo), and a GitHub Release with generated notes.
4. **Once the publish has landed**, point this repository's own fleet at it: `pnpm run sync:version`, then commit the two workflow files it rewrites.

Step 4 is deliberately after the publish rather than folded into step 1. The workflows `npm install -g border-collie@<version>`, so a pin bumped ahead of the publish would 404 every Tick that fired in the window between — including the half-hourly cron. A pin *behind* `package.json` is harmless, and is the normal state between steps 1 and 4: the fleet simply keeps running the last version that exists. A test enforces that one-sidedness, failing the build only if a pin names a version this package hasn't reached.

Step 4 governs *this* repository only. A repo scaffolded by `border-collie init` is pinned to the version of the CLI that scaffolded it, resolved at scaffold time rather than read out of the shipped template text — otherwise every published version N would hand out N-1 forever, since the tarball is built from the `v<N>` tag, which predates step 4's commit. The one case that can still name an unpublished version is scaffolding from a source checkout between steps 1 and 3, which is attended.

To rehearse a release without publishing, run the release workflow manually from the Actions tab (`workflow_dispatch`) — it runs the same gates and a `pnpm publish --dry-run` instead of a real publish.

### One-time bootstrap

Trusted publishing has to be bound to an npm package that already exists, so the very first release can't go through the workflow:

1. Publish the first version manually from a local machine: `pnpm publish`.
2. On npmjs.com, open the package's settings and add a trusted publisher: GitHub Actions, this repo, and the release workflow's filename (`release.yml`).
3. Renaming the release workflow file afterwards breaks this binding — npm matches on the exact filename. Re-register the trusted publisher with the new filename if you rename it.

## Continuous operation

This repository dogfoods itself: `.github/workflows/border-collie-tick.yml` runs `tick` against its own Scope — the parent issue labelled `border-collie:scope` (CONTEXT.md "Scope") — as a GitHub Actions job, so it makes progress with no laptop open. A Tick fires on pull request closure, on the Worker job completing, on manual dispatch, and on a half-hourly cron backstop; a concurrency group serialises Ticks, and every Tick recomputes the world from GitHub, so a dropped duplicate loses nothing.

Writes that must retrigger a workflow — dispatching a Worker's job, and a branch this Tick pushes back to an open PR — authenticate with a GitHub App installation token rather than the default `GITHUB_TOKEN`, which GitHub's own recursive-trigger guard silently ignores for exactly those writes. Running the workflow requires:

- `BORDER_COLLIE_APP_ID` (repository variable — not sensitive) and `BORDER_COLLIE_APP_PRIVATE_KEY` (repository secret): a GitHub App installed on this repository with contents, issues, and pull request write access, and Actions read/write access to dispatch and read back Worker job runs (deliberately excluding the separate Workflows permission, so a Worker can never rewrite the workflow *file* that runs it).
- `CLAUDE_CODE_OAUTH_TOKEN`: a subscription OAuth token (`claude setup-token`) for the headless sessions the Tick still runs inline — Conflict Workers and Refinement rounds.

Both workflows install the published CLI (`npm install -g border-collie@<version>`) rather than building the repository they check out. The checkout is the repo being *herded*, not the herder: a scaffolded target repo has no build of this package to run, and need not be a Node project at all. One consequence for this repository specifically — it is a consumer of its own package like any other, so a change to fleet behaviour reaches the fleet only once it is released, not when it merges.

The pinned version is deliberate rather than `@latest`: the cron backstop runs unattended, and a floating install would hand a sleeping fleet a breaking release. A repo keeps whatever version scaffolded it until its workflows are re-scaffolded with `border-collie init --force`.

Nothing in the Worker job installs the *target* repo's own dependencies — preparing a toolchain to build and test in is the Worker session's own job, guided by the target repo's `CLAUDE.md`.

`border-collie init` scaffolds both workflow files above into a fresh repository, creates the tracker labels the loop depends on, and prints this same checklist.

## Running the daemon as a service

`border-collie daemon` is a second way to run the fleet continuously, alongside GitHub Actions (above): one long-running process on a host you control, herding every repository your GitHub App is installed on instead of one repository per scaffolded workflow (ADR 0009). It walks the fleet on an interval — read fresh from the App's own installation list every poll, never a list border-collie stores — and runs one Tick per repository due, each with its own token minted for that repository alone and its own Worker Attempts dispatched into detached, self-removing containers. Two Ticks for one repository never overlap, and one repository's slow Tick never delays another's.

```
npm install -g border-collie
border-collie daemon
```

It never returns on its own; stop it the way you would any other long-running process. A restart loses no work in flight — every session container runs detached and settles its own Attempt against the tracker itself, so the daemon that comes back simply lists what is still running (by container label) and picks up where it left off. **Upgrading is an install and a restart** — `npm install -g border-collie@latest`, then restart the service — there is no per-repository workflow file to re-scaffold or version-pin.

Requires:

- **Docker** (or another `docker`-CLI-compatible runtime) on the host, to run session containers.
- `BORDER_COLLIE_APP_ID` and `BORDER_COLLIE_APP_PRIVATE_KEY` in the environment: the same GitHub App `init` prints the checklist for, installed on every repository you want herded. Unlike the Actions path, the daemon holds the private key itself and mints a short-lived, repository-scoped installation token per Attempt rather than delegating that to a workflow step.
- `CLAUDE_CODE_OAUTH_TOKEN` in the environment: a subscription OAuth token (`claude setup-token`), handed to every session container.
- A session image named by `--image` or `BORDER_COLLIE_WORKER_IMAGE`: the border-collie base image (Node, git, the GitHub CLI, Claude Code and border-collie itself) a Worker Attempt's container runs from.

Other flags: `--poll-seconds` (default 30 — how often the fleet is polled, and how long a repository must idle before it is due again), `--state-dir` (default `~/.border-collie` — where the daemon keeps its own local checkout of each repository, needed for Conflict Worker and Refinement round dispatch until issue #181 moves those into containers too), `--probe-model` (default `sonnet` — the model the circuit breaker's recovery probe runs on), `--transcript-retention-days` or `BORDER_COLLIE_TRANSCRIPT_RETENTION_DAYS` (default 14 — how long a session container's transcript is kept under `<state-dir>/transcripts` before the daemon's own retention sweep deletes it; a transcript whose Attempt is still running is never removed, however old), `--fleet-config` (default `<state-dir>/fleet.json` — fleet policy, below).

After each repository's Tick, the daemon prunes that repository's own transcript directory alone, reading which sessions are still live fresh from the container labels. A sweep that fails is reported and skipped, the same way an unreachable repository is: it neither fails that repository's Tick nor touches any other repository's.

### Fleet policy

There is no `border-collie.json` any more — it lived in the target repository, which was always the wrong place for loop policy a repository could edit out from under the daemon herding it (ADR 0009). Instead, `--fleet-config`'s file holds fleet-wide defaults plus per-repository overrides, read fresh every Tick so an edit takes effect without a restart:

```json
{
  "defaults": { "max_open_prs": 5, "worker_model": "sonnet" },
  "repositories": {
    "acme/website": { "max_open_prs": 10 },
    "acme/internal-tools": {
      "timezone": "America/New_York",
      "work_start_hour": 20,
      "work_end_hour": 8
    }
  }
}
```

Both `defaults` and each entry under `repositories` (keyed by `"owner/name"`) accept the same fields — `max_workers`, `max_open_prs`, `worker_model`, `retry_model`, `worker_timeout_minutes`, `worker_stall_minutes`, `worker_max_turns`, `worker_max_cost_usd`, and `timezone`/`work_start_hour`/`work_end_hour` together as the working-hours gate. A field a repository states wins over `defaults`; a field neither states falls back to this package's own built-in default. An unknown key is a named error rather than silently ignored, and a missing file is valid — every repository simply runs on the built-in defaults.

A minimal systemd unit:

```ini
[Unit]
Description=border-collie daemon
After=network-online.target docker.service
Wants=network-online.target
Requires=docker.service

[Service]
Environment=BORDER_COLLIE_APP_ID=123456
EnvironmentFile=/etc/border-collie/env
ExecStart=/usr/bin/border-collie daemon --image ghcr.io/you/border-collie-base:latest
Restart=on-failure
User=border-collie

[Install]
WantedBy=multi-user.target
```

Put the two secrets (`BORDER_COLLIE_APP_PRIVATE_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`) in `/etc/border-collie/env`, readable only by the `border-collie` user, rather than the unit file itself. Enable and start it with `systemctl enable --now border-collie`; upgrade with `npm install -g border-collie@latest && systemctl restart border-collie`.

A repository the daemon cannot reach this poll — a revoked installation, a network blip — is reported and skipped; the rest of the fleet still ticks.
