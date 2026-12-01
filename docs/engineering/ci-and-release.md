# CI, release & distribution

## Local tasks (mise)

`mise.toml` pins `go`, `golangci-lint`, `goreleaser`, `govulncheck`, `go-licenses`, `syft` and `jactionlint`
(checksums in `mise.lock`), and defines these tasks. `mise.ci.toml` pins `cosign` and `shellcheck`, which only
CI installs (`MISE_ENV=ci`): `release.yml` signs with cosign, and local snapshots skip signing.

| Task | Runs |
|---|---|
| `mise run check` | lint + test + vuln. **This is the single verification command in CLAUDE.md** |
| `mise run lint` | `lint:go` (golangci-lint), `lint:prose` (`.claude/rules/writing.md` checks), `lint:actions` (jactionlint with the default profile from `.github/jactionlint.yaml`, shellcheck on `run:` scripts, from `mise.ci.toml` in CI and the system shellcheck locally, annotations under GitHub Actions), `lint:licenses` (`scripts/licenses.sh -check`: no forbidden, restricted or unknown licenses on any release platform) and `lint:tidy` (`go mod tidy -diff`: go.mod and go.sum are tidy) |
| `mise run test` | `go test -race -count=1 ./...` |
| `mise run test:golden -- -update` | regenerates golden files (review the diff!). Sets `GOLDEN_UPDATE=1`, which `internal/testutil.Golden` and testscript's `UpdateScripts` honour |
| `mise run fuzz` | runs every Go fuzz target (`func FuzzXxx`) for 60 s each; `mise run fuzz -- 10s` sets another duration. Passes when a repo has no targets |
| `mise run docs` | regenerates the CLI reference (`docs/cli/`), the generated `docs/reference/` pages and `docs/public/schemas/` with `scripts/gendocs`, and the site data files with `scripts/gensite`, and fails if a checked-in copy differs |
| `mise run lint:docs` | `oxfmt --check` and `oxlint --deny-warnings` on the docs site's config, scripts, theme and components (part of `lint`; tools from `mise.docs.toml`) |
| `mise run docs:build` | the docs site checks in order: `mise run docs`, the `llms.txt` and raster icon stale checks, the snippet check (`gendocs -snippets`), the contrast and unit tests (`node --test`), `vitepress build` (which renders a social card per page), the social card check, the third-party request check, the docs URL check against the built site, the never-on-the-site check (`TestNeverOnSite` in `scripts/gensite` with `DOCS_DIST`) and `lychee --offline`. Needs `MISE_ENV=docs mise install` and `aube install --frozen-lockfile` in `docs/` first. `docs:dev` and `docs:preview` serve the site |
| `mise run docs:a11y` | after `docs:build`: axe-core through `@axe-core/playwright` (WCAG 2.2 A and AA plus best practices) on the home page, a guide, a CLI page and the config reference in both themes, the reduced-motion check, and a log of every request that leaves the site. Needs Chrome: `CHROME_PATH`, or `google-chrome` or `chromium` on `PATH` |
| `mise run snapshot` | `goreleaser release --snapshot --clean --skip=sign`. Keyless cosign needs CI's OIDC token, and goreleaser OSS can't make `signs:` conditional, so local snapshots skip signing. The snapshot builds the container image once per platform into the local Docker daemon, so it needs Docker |
| `mise run sibling:diff` | compares the files shared with relgap ([.claude/rules/siblings.md](../../.claude/rules/siblings.md)) |

## GitHub Actions workflows

| Workflow | Trigger | Jobs |
|---|---|---|
| `ci.yml` | PR (also when labelled), push main | lint; test matrix (ubuntu and windows on PRs; macos too on push main, the release-please PR and PRs labelled `ci:fulltest`) on the Go minor of the `go` directive; fuzz (`mise run fuzz`); docs-up-to-date; schema tests; SARIF dry run (upload-sarif with `CODEQL_ACTION_TEST_MODE` on each SARIF golden, so nothing is uploaded); completion-shells (the completion scripts in bash 5, bash 3.2, zsh, fish, nushell, pwsh on the same OSes as the test matrix and Windows PowerShell 5.1); goreleaser snapshot (6 archives, checksums, SBOMs, third-party notices, completions and man pages in every archive, man pages identical on a second run, and the container image where the repo has a `Dockerfile`); `ci-ok`, the required gate |
| `security.yml` | PR, push main, weekly | govulncheck (SARIF to code scanning; fails its run, doesn't gate merges); zizmor (SARIF to code scanning, which the ruleset's code scanning rule gates); dependency review (PRs); `security-ok`, the required gate |
| `live.yml` | nightly, manual, PRs that change `mise.e2e.toml`, `mise.e2e.lock`, `testdata/terragrunt/` or the workflow | `emulators`: inventory layers against moto and Floci service containers, pinned by digest (`mise run test:emulator`). `e2e`: with `MISE_ENV=e2e`, the cross-account `move` e2e and the drift e2e (terraform and tofu) against moto (`mise run test:move-e2e`, `mise run test:drift-e2e`), with the aws provider in `actions/cache`. `terragrunt-contract`: the pinned terragrunt against the recordings (`mise run test:contract`), with the raw diff in the step summary. A failed scheduled run notifies the owner through GitHub. **No AWS account needed.** An optional real-AWS OIDC job is added only if a sandbox account ever exists |
| `release-please.yml` | push main | as the `sassdavid-renovate` app, from the `renovate` environment, so CI runs on the release PR without an approval: opens or updates the release PR (version bump + CHANGELOG.md from Conventional Commits). On merge it creates the tag and a draft release (`draft` + `force-tag-creation`), then calls `release.yml` and `docs.yml` |
| `release.yml` | called by `release-please.yml` when a release is created; manual, with an existing tag. No tag trigger: the app's tag would start it twice | goreleaser: binaries, checksums, SBOM, cosign keyless signature, attestations. The Homebrew cask and the Scoop manifest are kept as the `package-manifests` workflow artifact until M19 publishes them and the container image. Secrets: `HOMEBREW_TAP_TOKEN`, `SCOOP_BUCKET_TOKEN` (unused until M19) |
| `renovate.yml` | push main, weekly (Mondays 01:17 UTC, inside the lock file maintenance window), manual | self-hosted Renovate as the `sassdavid-renovate` GitHub App, from the `renovate` environment (deployment branch `main`, secret `RENOVATE_APP_PRIVATE_KEY`, variable `RENOVATE_APP_CLIENT_ID`). Rules in `renovate.json`. Commits through the API, so they're signed; `mise lock` is allowed, so `mise.lock` follows `mise.toml` |
| `docs.yml` | PR; called by `release-please.yml` after a release; manual (a ref, the latest release tag by default) | `changes` decides whether a PR touches the site or its generators; then with `MISE_ENV=docs`: `aube install --frozen-lockfile`, `mise run lint:docs`, `mise run docs:build` and `mise run docs:a11y` (with the runner's Google Chrome), then on a release or a manual run `actions/deploy-pages` to the `github-pages` environment (engineering ADR-0016). The custom domain and "Enforce HTTPS" are in the repository's Pages settings. `docs-ok`, the required gate |
| `renovate-regen.yml` | pushes to `renovate-self-hosted/**` | `generate`, without secrets: `aube install` in `docs/` and `mise run docs:regen` (for example `docs/parts/supported-versions.md` after a terragrunt or tofu update), then uploads the changed files. `commit`: accepts paths under `docs/` only and commits them with `createCommitOnBranch` as the `sassdavid-renovate` app, from the `renovate-regen` environment (deployment branches `renovate-self-hosted/**`, the same secret and variable names as `renovate`), so CI runs on the signed commit (engineering ADR-0018) |
| `renovate-config.yml` | PR and push main that change `renovate.json` | `renovate-config-validator --strict` with the Renovate version that `renovate.yml` runs |

Rules:
- Actions are pinned by commit SHA (Renovate updates them).
- `permissions:` start at `{}` and each job gets only what it needs. Release gets `id-token: write`, `attestations: write`, `contents: write` and `packages: write` (ghcr.io).
- Release tags are created only by release-please, never by hand.
- A pull request run cancels the older run of the same PR. Each push to `main` has its own
  concurrency group, so every commit gets a result.
- Workflows install tools with `jdx/mise-action` from `mise.toml` and `mise.lock`, so a tool has
  one version, a locked checksum (`mise install --locked`) and Renovate updates. `install_args` or
  `MISE_ENABLE_TOOLS` limits a job to the tools it uses. A tool that only one job needs goes in a
  config environment, `mise.<env>.toml` with its own `mise.<env>.lock`, loaded with
  `MISE_ENV=<env>`, so other jobs and laptops never install it. Use a `setup-*` action, a package
  manager or a download only for what mise can't install (OS packages such as zsh or
  bash-completion), with the version pinned. The example workflows in `docs/ci/` follow the same
  rule with the user's mise files.

## Required checks and auto-merge

The `main-protection` ruleset requires three checks from the GitHub Actions app: `ci-ok` from
`ci.yml`, `docs-ok` from `docs.yml` and `security-ok` from `security.yml`. Its code scanning rule
also blocks a pull request that adds a zizmor alert, because zizmor-action uploads its findings to
code scanning instead of failing the job (engineering ADR-0018). Auto-merge is allowed, so a pull
request can wait for the checks and merge itself. relgap-action and tfcensus-action have the same
ruleset without `docs-ok`. Sources, checked on 2026-12-01: the GitHub docs pages "Available rules
for rulesets", "Set code scanning merge protection", "Managing auto-merge for pull requests in your
repository", the REST pages "Update a repository ruleset" and "Update a repository", and the
zizmor-action README.

Set it up in the web UI, after the checks have run once on a pull request (the check search lists
only checks that ran recently):

1. Settings, Rules, Rulesets, `main-protection`.
2. Tick "Require status checks to pass". Leave "Require branches to be up to date before merging"
   off: with it, Renovate rebases every open branch after each merge.
3. Under "Additional settings", "Add checks": type `ci-ok`, pick the source "GitHub Actions" and
   click the plus. Do the same for `docs-ok` (tool repos only) and `security-ok`.
4. Tick "Require code scanning results". Under "Required tools and alert thresholds", "Add tool":
   `zizmor`, with Alerts "Errors and Warnings" and Security alerts "High or higher". zizmor writes
   its high findings as errors and its medium ones as warnings, and gives them no security
   severity, so the Alerts threshold is the one that applies. The check counts only alerts in code
   the pull request changed. Save changes.
5. Settings, General, Pull Requests: tick "Allow auto-merge".
6. Issues, Labels, New label: `ci:fulltest`, "Run the CI jobs on macOS too".

Or with `gh`, as a user whose token has the Administration write permission (a classic token with
`repo`, or a fine-grained token with "Administration: Read and write"). The PUT replaces the whole
ruleset, so the first command copies the current rules and replaces the status check and code
scanning rules. In an action repo, drop `docs-ok` from the list:

```sh
repo=sassdavid/tfcensus
id=$(gh api "repos/$repo/rulesets" --jq '.[] | select(.name == "main-protection") | .id')
gh api "repos/$repo/rulesets/$id" --jq '{name, target, enforcement, conditions, bypass_actors,
  rules: ([.rules[] | select(.type != "required_status_checks" and .type != "code_scanning")] +
  [{type: "required_status_checks", parameters: {strict_required_status_checks_policy: false,
  do_not_enforce_on_create: false, required_status_checks: [{context: "ci-ok", integration_id: 15368},
  {context: "docs-ok", integration_id: 15368}, {context: "security-ok", integration_id: 15368}]}},
  {type: "code_scanning", parameters: {code_scanning_tools: [{tool: "zizmor",
  alerts_threshold: "errors_and_warnings", security_alerts_threshold: "high_or_higher"}]}}])}' >ruleset.json
gh api --method PUT "repos/$repo/rulesets/$id" --input ruleset.json
gh api --method PATCH "repos/$repo" -F allow_auto_merge=true
gh label create ci:fulltest --repo "$repo" --description "Run the CI jobs on macOS too"
gh api "repos/$repo/rules/branches/main" --jq '.[].type'   # lists required_status_checks and code_scanning
```

15368 is the GitHub Actions app (`gh api apps/github-actions --jq .id`).

To merge a pull request once its checks pass, click "Enable auto-merge" on it, or run
`gh pr merge <number> --auto --squash`. A zizmor finding that is wrong for this repo gets a
`# zizmor: ignore[<audit>]` comment with the reason on that line.

## Renovate

Self-hosted Renovate keeps dependencies current: `renovate.yml` runs it after every push to
`main`, weekly and by hand as the
`sassdavid-renovate` GitHub App, and `renovate.json` holds the rules. The decisions and their
reasons are in [ADR-0015](adr/0015-dependency-updates-renovate.md).

Setup for a repo, all in the GitHub UI:

1. Install the app on the repo: github.com/settings/installations, `sassdavid-renovate`,
   Configure, Repository access.
2. The app needs the permissions that `renovate.yml` asks for: Contents, Pull requests,
   Workflows, Issues and Commit statuses write; Checks, Administration, Dependabot alerts, Merge
   queues and Metadata read.
3. Settings, Environments: create `renovate` with the deployment branch `main`, the secret
   `RENOVATE_APP_PRIVATE_KEY` (the app's `.pem`) and the variable `RENOVATE_APP_CLIENT_ID`. In
   the tool repos, also create `renovate-regen` with the deployment branch rule
   `renovate-self-hosted/**` and the same secret and variable, for `renovate-regen.yml`.
4. Turn on Issues, for the Dependency Dashboard.
5. Settings, Advanced Security: turn on the dependency graph and Dependabot alerts. Leave
   Dependabot security updates off, so it doesn't open the same PRs as Renovate.
6. Run the workflow once by hand (Actions, renovate, Run workflow) and check the result.

How to check a run:

- The run log ends with `"result": "done"` and `"exitCode": 0`. A `WARN:` or `ERROR:` line
  names the problem.
- The Dependency Dashboard issue lists open PRs, updates held by the 3-day cooldown ("Pending
  Status Checks"), updates waiting for the lock file maintenance window ("Awaiting Schedule") and
  failed lookups. Tick a checkbox there and run the workflow to act on it before Monday.
- A PR that touches `mise.toml` also changes `mise.lock`. If it doesn't, the
  `RENOVATE_ALLOWED_UNSAFE_EXECUTIONS` line is missing.
- Changes to `renovate.json` are checked by `renovate-config.yml` on the pull request. Locally:
  `docker run --rm -v "$PWD:/repo:ro" -w /repo ghcr.io/renovatebot/renovate:<version> renovate-config-validator --strict`,
  with the version from `renovate.yml`.

`renovate.yml` and `renovate-config.yml` are the same in both tool repos, both action repos and
`sassdavid/action-test`, and `renovate.json` matches the sibling repo (`mise run sibling:diff`).
Renovate opens the same update in each repo on its own run. Merge the pair together:
`mise run sibling:diff` fails on `mise.lock`, `go.mod` or a workflow while only one side has it.

In tfcensus every run logs `MetadataLookupWarning: received unexpected error ... ENOTFOUND`. The
Dockerfile's `gcr.io` image makes Renovate try Google credentials, which probes the GCP metadata
server that a GitHub runner doesn't have. Renovate then looks the image up anonymously, so the
warning needs no action.

## Renovate app key rotation

The `sassdavid-renovate` app signs its installation tokens with a private key. Keys don't expire,
an app can hold up to 25 of them, and GitHub recommends a second key so a rotation has no downtime
(GitHub docs page "Managing private keys for GitHub Apps", checked on 2026-12-01). Rotate the key
when it may have leaked, when someone who had the `.pem` loses access, and once a year.

The key is the secret `RENOVATE_APP_PRIVATE_KEY` in 8 places. The variable
`RENOVATE_APP_CLIENT_ID` doesn't change.

| Repository | Where | Read by |
| --- | --- | --- |
| relgap, tfcensus | environment `renovate` | `renovate.yml`, `release-please.yml` |
| relgap, tfcensus | environment `renovate-regen` | `renovate-regen.yml` |
| relgap-action, tfcensus-action | environment `renovate` | `renovate.yml`, `release-please.yml` |
| action-test | environment `renovate` | `renovate.yml` |
| advent-of-code-rust | repository secret (a private repo on GitHub Free has no environments) | `renovate.yml` |

1. github.com/settings/apps, `sassdavid-renovate`, General, Private keys: "Generate a private
   key". The browser downloads the new `.pem`. Keep the old key until step 5.
2. Compare the file's fingerprint with the one GitHub lists for the new key:
   `openssl rsa -in new.pem -pubout -outform DER | openssl sha256 -binary | openssl base64`.
3. Replace the secret in all 8 places with the whole file, including the `BEGIN` and `END` lines.
   In the web UI: Settings, Environments, the environment, `RENOVATE_APP_PRIVATE_KEY`, edit; in
   advent-of-code-rust: Settings, Secrets and variables, Actions. Or with `gh`, as a user whose
   token has the Administration and Secrets write permissions:

   ```sh
   pem=new.pem
   for repo in relgap tfcensus relgap-action tfcensus-action action-test; do
     gh secret set RENOVATE_APP_PRIVATE_KEY --repo "sassdavid/$repo" --env renovate <"$pem"
   done
   for repo in relgap tfcensus; do
     gh secret set RENOVATE_APP_PRIVATE_KEY --repo "sassdavid/$repo" --env renovate-regen <"$pem"
   done
   gh secret set RENOVATE_APP_PRIVATE_KEY --repo sassdavid/advent-of-code-rust <"$pem"
   ```

4. Check every place. Start `renovate.yml` by hand in all 6 repositories
   (`gh workflow run renovate.yml --repo sassdavid/<repo>`) and wait for green runs.
   `release-please.yml` uses the same `renovate` secret, so its next run on `main` confirms it.
   The `commit` job of `renovate-regen.yml` runs only when a generated file changed: the next
   Renovate PR that moves a version shown in the docs, such as the action pin in `docs/ci/`,
   confirms the `renovate-regen` secret.
5. Delete the old key on the app's page once every place passed. Until then the old key can still
   sign tokens.
6. Delete the `.pem` from your computer. The secrets are the only copies a workflow needs, and a
   lost key is replaced by generating a new one.

## goreleaser essentials

- Targets: `linux/{amd64,arm64}`, `darwin/{amd64,arm64}`, `windows/{amd64,arm64}`, built with `CGO_ENABLED=0`, `-trimpath`, `-ldflags "-s -w -X github.com/sassdavid/tfcensus/internal/buildinfo.version=..."` (`main` only calls `cli.Run`, so the ldflags variables live in `internal/buildinfo`, per ADR-0008 #2).
- `sboms:` via syft; `signs:` cosign `sign-blob --bundle` on the checksum file.
- A `before` hook runs `scripts/licenses.sh`, and every archive carries `LICENSE`, `README.md` and `third_party_licenses/`: the license, notice and patent files of each compiled module and of Go, plus `THIRD_PARTY_NOTICES.md`, which links each module's source ([ADR-0012](adr/0012-third-party-notices.md)). The container image has the same files under `/usr/share/doc/tfcensus/`. A second hook runs `scripts/completions.sh`, and every archive also carries `completions/` (bash, zsh, fish, ps1) and `manpages/*.1.gz` ([ADR-0013](adr/0013-shell-completion-and-man-pages.md)).
- `release.use_existing_draft` finds release-please's draft by name (`{{ .Tag }}`), uploads the assets, then publishes it. `releases/latest` never points at a release without assets, and this works with immutable releases.
- `homebrew_casks:` (replaces `brews:`) publishes to the tap `sassdavid/homebrew-tap`. Until M19, `skip_upload: true` keeps the cask and the Scoop manifest in `dist/` (decided 2026-11-13, [roadmap research](../plan/roadmap-research.md)). Attestation runs even if a publisher fails. The cask installs the archive's scripts and man pages with `completions:` and `manpages:` (`manpages/*.1.gz` is a glob over the archive files).
- `scoops:` for Windows, to the bucket `sassdavid/scoop-bucket` (same as relgap). Scoop has no completion stanza, so `post_install` prints the `$PROFILE` line for `current\completions\tfcensus.ps1`. `nfpms:` (deb/rpm) is optional and comes later.
- `dockers_v2` is for CI use: image `ghcr.io/sassdavid/tfcensus` bundles nothing else. Users mount their own terragrunt and terraform. `disable: "{{ not .IsSnapshot }}"` keeps it out of releases until M19, and snapshots (CI's too) still build it.

## Distribution order

1. GitHub Releases (binaries + `install.sh`, verified with checksums).
2. Homebrew tap.
3. `mise use github:sassdavid/tfcensus` works on day one with no registry entry.
4. aqua-registry PR (`aqua:sassdavid/tfcensus`), followed by a mise registry PR (`registry/tfcensus.toml`) once there's some adoption.
5. `go install github.com/sassdavid/tfcensus/cmd/tfcensus@latest`, documented as unsigned.

## Versioning

- SemVer. In `0.x`, a minor release may break things, and each break is called out in the changelog under "⚠ BREAKING".
- The JSON output and config schemas carry their own `schema_version` that changes independently of the binary version.
- Support policy: the latest minor only, until 1.0.
