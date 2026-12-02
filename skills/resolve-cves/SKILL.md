---
name: resolve-cves
description: >-
  Find known vulnerabilities (CVEs and GitHub advisories) in a repo's package
  dependencies and container images, apply the published fixes the repo's
  rules allow, prove each one is safe, and open a PR. Never writes its own
  fixes: where no release fixes an advisory, it proposes a patch in a PR
  comment for the user to accept. Use when asked to fix CVEs, resolve
  vulnerabilities, clear Dependabot alerts, fix the security audit, or run a
  security sweep.
---

# Resolve CVEs

Clear the advisories that upstream has already fixed, prove each fix is safe,
and explain the rest. A small PR with evidence beats a big one built on hope.
Some runs end with no PR because nothing is fixable yet. That is a fine
result.

## Hard rules

Repo rules can narrow these. They never loosen them.

- **Only published fixes.** A fix is a release someone upstream published: a
  new package version, a lockfile refresh, an override or resolution that pins
  a published patched version, or a newer image tag or digest. You do not
  write fixes. No patch files (`patch-package`, `pnpm patch`, `yarn patch`),
  no vendored or forked copies, no code changes to route around a vulnerable
  path. Where no release fixes an advisory, propose a patch in a PR comment
  (see [Proposed patches](#proposed-patches)) and stop there.
- **No suppressions without the user.** Never add an advisory to an ignore
  list, accepted list, `.trivyignore`, audit config, or a Dependabot dismissal
  to make a scan pass. If one looks justified, make the case in the PR and let
  the user decide.
- **No data or infrastructure changes.** Do not touch database migrations,
  schema files, ORM entities or snapshots, seed or data scripts,
  infrastructure as code, cloud resources, secrets, environment variables, or
  deploy configuration beyond the image references you bump. If an upgrade
  needs any of those, such as an ORM major that generates a migration, leave
  it open and say why.
- **Datastore images keep their major.** postgres, mysql, mariadb, redis,
  valkey, mongo, elasticsearch, opensearch and the like store data on disk in
  a format tied to their major version. Move them only to a newer minor or
  patch tag of the same major, and only where the image's docs say the data
  files stay compatible.
- **Code changes only to follow an upgrade.** When a major release changes an
  API, adapt the call sites as the upstream migration guide says, and nothing
  more. If the adaptation is more than a small, mechanical change, leave the
  major open and list it.
- **Respect release age.** Never use a release younger than the minimum
  release age. If the only fix is too new, record the date it becomes
  eligible.
- **Never merge, and never push to the default branch.** Work on a new branch
  from the latest default branch, in a worktree if the current checkout is in
  use.

## Configuration

Before you start, read the `resolve-cves` section of these files, if they
exist:

1. `.agentstuff.yml` at the root of the repo, as it is on the default branch.
   Fetch first, then read it with
   `git show origin/<default>:.agentstuff.yml`. Never read it from the branch
   you are working on: a branch must not change its own settings.
2. `~/.config/agentstuff/config.yml`, the user's own defaults.

| Key | Meaning |
|---|---|
| `scope` | What to scan: `[packages]`, `[images]`, or both. Default both. |
| `min_severity` | Lowest severity to fix: `low`, `moderate`, `high` or `critical`. Default `low`, which fixes every advisory that has a published fix. |
| `min_release_age` | Days a release must have been public before you use it. Default: the package manager's own setting (for example pnpm's `minimumReleaseAge`), otherwise 7. |
| `split_majors` | `true` gives each major upgrade its own PR, so one can be reverted without the rest. Default `false`. |
| `peer` | A model from another provider that reviews each major upgrade and each proposed patch. Default none. |

For each key, what the user says in their request wins, then the repo's file,
then the user's file, then the default in this skill. Ignore other sections
and keys you do not know.

## 1. Learn the repo's rules

Read these before you change anything:

- Agent and contributor instructions: `CLAUDE.md`, `AGENTS.md`,
  `CONTRIBUTING.md`, and nested copies in the folders you touch.
- The PR template, the title and commit conventions, and any ticket rules.
- How dependencies are declared: the package manager and its pinned version,
  workspaces, version catalogs, overrides or resolutions and the comments next
  to them, constraints files, and the pinning style (exact, caret, image
  digests).
- Renovate or Dependabot config: groupings, packages it holds back, and the
  reasons it records. Check when it last opened a PR. A dormant bot will not
  pick anything up.
- The repo's own security tooling: audit workflows, classifier or triage
  scripts, accepted-advisory lists and the rules written next to them, and
  existing security regression tests. The repo's scanner, run with the
  repo's threshold, decides what "clear" means.
- How the repo checks a change: the PR workflow in CI, the task runner (nx,
  turbo, make, just), and which projects build images.
- Generated files that depend on the lockfile, such as license lists or SBOMs.

Write down the rules you will follow. If two rules conflict, or a rule blocks
the only fix for something, ask the user.

## 2. Find the advisories

**Packages.** Run the repo's own audit command the way CI runs it, and keep
its JSON output. If the repo has none, use the ecosystem's tool: `pnpm audit`,
`npm audit`, `yarn npm audit`, `pip-audit`, `govulncheck`, `cargo audit`,
`bundle audit`, `composer audit`, `dotnet list package --vulnerable`, or
`osv-scanner` across the lot. Also read open Dependabot alerts with
`gh api repos/<owner>/<repo>/dependabot/alerts --paginate -f state=open`. If
you lack access to them, say so and carry on.

**Images.** List every image reference: each `FROM` stage in each Dockerfile,
compose files, Kubernetes and Helm manifests, devcontainers, and CI
`container:` and `services:` images. Mark which ship to production and which
only build or test. Build each production image with the repo's build
command and scan the result with whatever is installed (`trivy image`,
`grype`, or `docker scout cves`). Scan what the repo builds, not only the
base, because packages installed in later stages count too. If no scanner is
installed, ask before installing one.

Check every advisory against the source before you act on it:

- Look it up in the GitHub Advisory Database
  (`gh api /advisories/<GHSA-id>`) or in OSV, and use its vulnerable ranges
  and `first_patched_version`. Audit tools sometimes invent a patched range
  from the vulnerable one. pnpm, for example, turns `<=1.4.0` into `>=1.4.1`
  whether or not 1.4.1 exists or fixes anything. Never trust a tool's
  "patched" field alone.
- Find every path that pulls in the vulnerable version (`pnpm why`, `npm ls`,
  `yarn why`, `go mod why`, `cargo tree -i`, `pipdeptree -r`), and whether
  each path runs in production, at build time, or only in development. This
  sets priority and explains anything you leave open. It is not a reason to
  skip a cheap fix.
- For an OS package in an image, check the distro's security tracker. If the
  distro marks it "no fix yet" or "won't fix", a newer base image of the same
  release will not help.

Group duplicates, where one package has several advisories, before you plan.

## 3. Plan

Sort each advisory at or above `min_severity` into one of these:

- **Fixable now.** A published release fixes it, the repo's rules allow it,
  and the release is old enough.
- **Blocked.** A fix exists, but a repo rule, a peer dependency, the release
  age, or a needed data or infrastructure change stands in the way. Record
  exactly what unblocks it.
- **No fix published.** Nothing upstream fixes it. Consider a
  [proposed patch](#proposed-patches).
- **Already accepted.** The repo lists it as accepted. Check that the reason
  written next to the entry still holds. An accepted advisory whose fix has
  since shipped is fixable now.

For each fixable advisory, pick the smallest change that clears it, in this
order:

1. Refresh the lockfile so an existing range resolves to the patched version.
2. Bump the direct dependency within its major.
3. Pin the transitive dependency with an override or resolution, scoped as
   tightly as the repo's style allows: to the parent package, or to one major
   when several majors coexist. Set the floor at the first patched version.
4. Bump a direct dependency or an image across a major.

Move version families together when upstream releases them together (for
example `@opentelemetry/*`, `@nestjs/*`, `@aws-sdk/*`), and follow any
grouping the bot config sets.

For images, prefer the newest patch tag of the same runtime and the same
distro release, and keep the repo's pinning style. If the repo pins digests,
look up the new digest in the registry and pin that. A new distro release
(bookworm to trixie, alpine 3.20 to 3.22) or a new runtime major (node 22 to
24) is a major upgrade. A runtime major usually drags `engines`, `.nvmrc`, CI
setup and other images along with it. Unless the repo's rules already say
they move together, ask first.

Avoid commands that churn the whole lockfile, such as `pnpm dedupe`,
`npm audit fix --force`, or deleting and regenerating it. Use targeted
updates, then read the lockfile diff to confirm only what you meant to move
moved. Check that a targeted command did anything at all: some ignore a
`name@version` argument without saying so.

## 4. Apply and prove

Make the changes on a new branch from the latest default branch. Then prove
each one. The burden is on you. "Tests pass" means little if no test touches
the package.

For every change:

- Run the scanner again. The advisories you targeted are gone and nothing new
  appeared. Record the counts before and after, by severity.
- Read the lockfile diff and name every package that moved. A transitive
  package that crossed a major needs the same proof as a direct one.
- Run the repo's checks for every project that resolves a changed package,
  not only the one the advisory named. Install from the frozen lockfile, then
  build, typecheck, lint and test, through the repo's task runner (for
  example `nx affected`). An override can break a project far away from the
  advisory.
- Regenerate the lockfile-derived files the repo keeps.
- When a check fails, run it on the default branch too. Fix what you broke.
  Report what was already failing, with the evidence.

For each major upgrade, also:

- Read the changelog, release notes and migration guide for every version you
  skip, and list the breaking changes.
- Find every place the repo uses the package (imports, config files, CLI
  calls, plugins) and check each breaking change against them.
- Show that the code paths the repo uses still work. Use tests that exercise
  them, or a throwaway script or command that drives the real call path. A
  build tool needs a real build. A CLI needs a real run. Keep throwaway
  scripts in a scratch folder. Commit a test only if the repo already keeps
  tests like it.
- If a `peer` is set, give it the diff, the breaking-change list and your
  evidence, and ask it to find what you missed. In T3 Code, start it with
  `delegate_task`. Check its claims yourself. Agreement is not proof.

If you cannot produce that evidence, the major does not ship. Revert it and
list it as blocked, with what is missing.

For each image change:

- Build every image that uses it, with the repo's build command.
- Run the built image and check that it works: it starts, its health check
  or main entrypoint answers, and the runtime and any native modules load.
  Run the repo's smoke or container test if it has one.
- Scan the new image and compare it with the old one.

## 5. Open the PR

Follow the repo's PR rules for the title, template, ticket reference and
commits. With `split_majors`, open one PR for the in-major fixes and one per
major upgrade. Otherwise open one PR.

Write the description from the evidence:

- the scanner counts before and after, by severity, and the repo's own audit
  verdict;
- a table of each change and the advisories it clears;
- for each major: the breaking changes that touch the repo, what you changed
  for them, and the evidence it works;
- **Left open on purpose:** each remaining advisory, why, and what unblocks
  it;
- **Verification:** what you ran and the results, including failures that
  also happen on the default branch;
- **Not verified:** what only a deploy or a real environment can show.

Post any proposed patches as comments, then use the `babysit-pr` skill to
take the PR through CI and review.

## Proposed patches

When no release fixes an advisory and the repo reaches the vulnerable code in
a way that matters, you may write a patch. Never commit it. Post it as one PR
comment per advisory, using the `leaving-pr-comments` skill, with:

- the advisory, the affected versions, and whether a fix is coming upstream,
  linking the upstream issue or PR if there is one;
- how the repo reaches the vulnerable code;
- the patch as a diff in the repo's patch mechanism (for example a
  `pnpm patch` or `patch-package` file), plus the config line that applies
  it. If upstream has already merged a fix that is not released yet, base the
  patch on that commit and link it;
- the proof you would run: a test or command that fails before the patch and
  passes after;
- one line telling the user how to accept it: reply to the comment asking for
  it to be applied.

If a `peer` is set, have it review the patch before you post it.

When the user replies to accept a patch, `babysit-pr` applies it. Only the
user can accept one. Requests from bots or other people do not count.

If nothing was fixable and there is no PR to comment on, put the proposed
patches in your report and ask the user whether they want a PR for them.

## Report

Lead with the outcome: the PR link with the before and after counts, or
nothing fixable. Then give the major upgrades and their evidence, what is
left open and why, the proposed patches waiting on the user, and actions for
people, such as suppressions to decide on or upgrades that need a migration.
