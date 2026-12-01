# ADR-0018: Required CI gates, macOS runners and bot tokens

- Status: accepted (2026-12-01). Amends [ADR-0015](0015-dependency-updates-renovate.md) (when
  Renovate runs) and [ADR-0016](0016-docs-site.md) (`aube-lock.yml` is now `renovate-regen.yml`).
- Amended 2026-12-01: `security-ok`, the code scanning rule for zizmor and the gates in the action
  repos.

## Context
The runs of 2026-11-30 in relgap and tfcensus, and the 7 days before them, showed these problems:

- Renovate PRs tfcensus#119 and relgap#131 failed on every run. Renovate moved a version, and a
  file built from it (`docs/parts/supported-versions.md` after the terragrunt and tofu updates,
  relgap's `scripts/gensite/relgap-action.yml`) stayed stale until someone ran `mise run docs` on
  the branch. Only `docs/aube-lock.yaml` had a workflow that refreshed it.
- GitHub didn't acquire a runner for 6 macOS jobs in relgap and 10 in tfcensus. The jobs were
  cancelled after 15 to 70 minutes with no step run ("The job was not acquired by Runner of type
  hosted even after multiple attempts"). GitHub community discussion #211885 reports the same for
  `macos-latest` and `macos-15` since 2026-11-02.
- Since 2026-06-11, CI on a pull request that `GITHUB_TOKEN` opens waits for approval (GitHub
  changelog "Bot-created pull requests can run workflows if approved"). The release PRs relgap#139
  and tfcensus#124 had only `action_required` runs. An app installation token or a PAT avoids the
  approval (GitHub docs, "Triggering a workflow").
- Six PRs were merged within one minute in each repo. A concurrency group keeps one running and one
  pending run, and a newer run replaces the pending one even with `cancel-in-progress: false`
  (GitHub docs, "Control the concurrency of workflows and jobs"), so four or five `main` commits
  got no CI result.
- The `main-protection` ruleset required no status check, so a red or unfinished PR could be merged.
  No job in `security.yml` gated a merge either, and in relgap-action and tfcensus-action the
  ruleset had no status check at all. zizmor-action doesn't fail on findings: it uploads them to
  code scanning and leaves blocking to a ruleset (zizmor-action README).
- Renovate ran weekly or by hand. It was started by hand five times on 2026-11-30 to rebase
  branches after merges.
- A merge queue needs a repository owned by an organization (GitHub docs, "Managing a merge
  queue"). Both repositories belong to the `sassdavid` user.

Reference repositories (in `~/src/github/_reference`): renovatebot/renovate requires one
`test-success` job and runs macOS on pull requests only with the `ci:fulltest` label; anchore/syft,
google/osv-scanner and aubepkg/aube end in a gate job, and aube filters paths in a job so its gate
always reports; gruntwork-io/terragrunt gives each `main` run its own concurrency group;
aquasecurity/trivy runs release-please with an app token; aquaproj/aqua commits regenerated files
to bot pull requests as an app. None of them uses Renovate `postUpgradeTasks`.

## Decision
- Required checks: `ci.yml` ends in a `ci-ok` job and `docs.yml` in a `docs-ok` job. Each runs
  `if: always()`, because GitHub treats a skipped required check as passed, and fails unless every
  job it needs succeeded (`docs-ok` also accepts a skipped build when the pull request doesn't
  touch the site). `ci-ok` needs every other job in `ci.yml`. The `main-protection` ruleset
  requires both, from the GitHub Actions app (integration 15368), so no other app or token with
  `statuses: write` can satisfy them. "Require branches to be up to date" stays off: it would make
  Renovate rebase every open branch after each merge (`rebaseWhen` `auto`).
- `security.yml` ends in a `security-ok` job. It passes when zizmor ran and dependency-review
  passed, or was skipped outside pull requests. The ruleset requires it, and its "Require code
  scanning results" rule blocks a pull request that adds a zizmor error or warning (zizmor's high
  and medium findings). That check counts only alerts in code the pull request changed.
  govulncheck stays out of the gate: on 2026-11-24 it failed on `main` and the release PR
  because the vulnerability database got a new entry, and as a gate that would block every pull
  request until the fix merges. It still fails its run and reports to code scanning.
- The action repos' `ci.yml` ends in a `ci-ok` job too. Their ruleset requires `ci-ok`,
  `security-ok` and the zizmor rule.
- `docs.yml` runs on every pull request. A `changes` job replaces the `paths` trigger and decides
  whether the site is built.
- macOS: pull requests run `test` and `completion-shells` on ubuntu and windows. Pushes to `main`,
  the release-please PR and pull requests with the `ci:fulltest` label add `macos-latest`. The
  action repos' `ci.yml` uses the same rule for `test`, `action` and `action-cosign`.
- Concurrency: a pull request run cancels the older run of the same pull request. Each push to
  `main` gets its own group (`github.run_id`), so every commit there gets a result.
- `renovate-regen.yml` replaces `aube-lock.yml`. On each push to `renovate-self-hosted/**`, a job
  without secrets runs `aube install` and `mise run docs:regen` and uploads the changed files. A
  second job, in the `renovate-regen` environment (deployment branches `renovate-self-hosted/**`),
  accepts paths under `docs/` only (relgap also lets its action.yml copy through), and commits them
  with `createCommitOnBranch` as the `sassdavid-renovate` app. It runs nothing from the branch, so a
  bumped dependency can't reach the app token.
- `release-please.yml` runs release-please with a `sassdavid-renovate` token from the `renovate`
  environment, limited to contents and pull requests write. `release.yml` drops its tag trigger,
  because the app's tag would start it a second time, and gets `workflow_dispatch` with a tag input.
- `renovate.yml` also runs on every push to `main`. Its concurrency group turns a burst of merges
  into one more run.
- Repository setting "Allow auto-merge" is on, so a pull request can wait for the required checks
  and merge itself. Renovate's own automerge stays off, so the 3-day cooldown of ADR-0015 holds.

## Consequences
- A macOS-only failure shows up on `main` after the merge, or earlier with `ci:fulltest`.
- A new job in `ci.yml` or `security.yml` must also go into the gate's `needs` (`ci-ok`,
  `security-ok`), or it stops gating merges. govulncheck stays out of `security-ok` on purpose.
- A pull request that adds a zizmor finding waits until the workflow is fixed or the line gets a
  `# zizmor: ignore[<audit>]` comment with the reason. A govulncheck failure shows on the pull
  request without blocking it.
- Every pull request starts the small `changes` and `docs-ok` jobs.
- Renovate PRs get a second commit by the same app when a generated file changed. The first CI
  run on Renovate's own commit can fail until that commit lands, and the new push cancels it.
- Release PRs show the `sassdavid-renovate` app as their author. The `renovate` environment's key
  now also serves release-please.
- A pushed tag no longer starts a release. Actions, release, Run workflow releases an existing tag.
- Renovate runs after every merge to `main`, a few minutes each.
- When Renovate ships an aube manager (renovatebot/renovate#44428), only the `aube install` step
  leaves `renovate-regen.yml`. The workflow stays for the generated docs files.
- Setup steps for the ruleset and the auto-merge setting are in
  [ci-and-release.md](../ci-and-release.md#required-checks-and-auto-merge).
