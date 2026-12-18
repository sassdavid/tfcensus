# Go stack

**Every version below was checked on 2026-11-09:**
- Go modules: queried `proxy.golang.org/<module>/@latest`, and probed `/vN+1` to catch new major versions.
- Go toolchain: `go.dev/dl`.
- GitHub Actions: their GitHub releases.

**Re-checked on 2026-11-10 at M0** (same method): every pinned version below was still the latest,
except three AWS modules that were one patch newer (updated in the table).
Since 2026-11-15 Renovate keeps everything current, with a 3-day minimum release age
([ADR-0015](adr/0015-dependency-updates-renovate.md)). The versions in the tables below are the ones chosen and
checked by hand; `mise.toml`, `mise.lock`, `go.mod` and the workflows hold the current ones.

**Updated on 2026-11-11 at M5:** every direct and indirect Go module went to its `@latest` from
`proxy.golang.org`, queried one module at a time from the `go.mod` list. The owner waived the
3-day minimum age for this update, so the AWS modules released on 2026-11-10 are in. M5 added
`service/ec2`, `service/iam`, `service/route53` and `golang.org/x/time` at their latest versions.
relgap took the same bumps for the modules it shares.
Choices are justified in the [ADRs](adr/). Survey basis: go.mod files of gh, terragrunt, opentofu, trivy, syft, aqua,
goreleaser, chezmoi, k9s, golangci-lint.

## Toolchain (pinned in `mise.toml`)

| Item | Version | Note |
|---|---|---|
| Go | **1.27.5** toolchain; `go 1.27.0` directive per [version-policy.md](version-policy.md) | same as relgap |
| golangci-lint | **v2.16.0** | + golden config v2.16.0 ([ADR-0008](adr/0008-lint-config.md)) |
| gofumpt | built into golangci-lint | runs as a golangci-lint formatter (ADR-0008), with golines **v0.13.0** and goimports from the golden config; no separate binary |
| govulncheck (`golang.org/x/vuln`) | **v1.11.0** | |
| go-licenses (`github.com/google/go-licenses/v2`) | **v2.0.1** | collects third-party notices for the archives and fails on forbidden, restricted or unknown licenses ([ADR-0012](adr/0012-third-party-notices.md)); gh pins the same version |
| goreleaser | **v2.20.6** | |
| cosign | **v3.1.4** | pinned in `mise.ci.toml`, which the release job loads (`MISE_ENV=ci`) to sign `checksums.txt`; `mise run snapshot` skips signing, so mise installs no local copy |
| syft | **v1.57.2** | SBOMs for goreleaser `sboms:`, locally and in CI (installed by mise, so `anchore/sbom-action` isn't needed) |
| mise | **v2026.11.5** | pinned as `version:` of `jdx/mise-action` in workflows; `mise.lock` pins tool checksums |
| zizmor | **v1.32.0** | local workflow audit (`mise x zizmor@1.32.0 -- zizmor .github/workflows`); CI uses `zizmor-action`. Every audit is on, `self-repository` included: same-repository workflows are called with `$/` |
| arbitre | **v3.0.0** | `mise run lint:actions`, with `profile: default` in `.github/arbitre.yaml`. jdx's maintained fork of actionlint (MIT), called jactionlint until v2.7.2. v3.0.0 renamed it and rewrote it in Rust with the same rules, config keys and output (arbitre.jdx.dev/v3-migration). mise 2026.12.12 added `arbitre` to its registry and deprecated `jactionlint` (jdx/mise#17023), so CI pins that mise version or newer. It installs through the `packslip` backend, whose lock entry records the signing workflow (`release-v3.yaml`). v3.0.0 (2026-12-17) is younger than the 3-day minimum age; the owner asked for the latest release |
| shellcheck | **v0.12.0** | pinned in `mise.ci.toml`, which only CI jobs load (`MISE_ENV=ci`), so arbitre checks `run:` scripts with a fixed version (the ubuntu runner ships 0.9.0). Locally arbitre uses the system shellcheck (Homebrew), and mise installs no second copy |

## Docs site (pinned in `mise.docs.toml` and `docs/package.json`)

Checked on 2026-11-17 at M22 against the npm registry and GitHub releases, with the 3-day minimum
age except where the docs-site spec names the version ([ADR-0016](adr/0016-docs-site.md)).

| Item | Version | Note |
|---|---|---|
| node | **26.15.0** | current LTS line; only jobs with `MISE_ENV=docs` install it |
| aube | **2.10.1** | installs `docs/` from `docs/aube-lock.yaml`; lifecycle scripts denied (`docs/aube-workspace.yaml`) |
| lychee | **0.24.2** | `lychee --offline` on the built site |
| oxfmt | **0.82.0** | formats `docs/.vitepress`; an npm tool, so its lockfile is under `.mise/locks/` |
| oxlint | **1.97.0** | lints `docs/.vitepress` (`docs/.oxlintrc.json`); an aqua binary from the oxc project, like oxfmt. ESLint is slower and needs plugins; Biome would replace oxfmt too |
| VitePress | **1.6.4** | latest stable (2.0 is alpha) |
| vue | **3.5.45** | the version VitePress resolves, pinned so Renovate updates it |
| `@fontsource-variable/public-sans`, `@fontsource/ibm-plex-mono` | **5.3.0** | self-hosted OFL fonts ([docs-design](../plan/specs/docs-design.md)) |
| `@napi-rs/canvas` | **1.1.1** | draws the social cards and raster icons with Skia and the site's variable font; zero dependencies, published with provenance. resvg-js, which jdx's sites use, ignores a variable font's weight axis and has had no stable release since 2024-03 |
| playwright-core | **1.65.1** | drives the runner's Chrome for `mise run docs:a11y`; zero dependencies, downloads no browser. puppeteer-core 25 needs a chromium-bidi without provenance, which aube rejects |
| `@axe-core/playwright` | **4.14.0** | runs axe-core 4.14.0 in those pages, the version Lighthouse 13.6.0 bundles |

## Libraries

| Concern | Module | Latest | Why / alternatives rejected |
|---|---|---|---|
| CLI | `github.com/spf13/cobra` (+ `spf13/pflag`) | v1.10.2 (+ v1.1.0) | [ADR-0002](adr/0002-cli-cobra.md) |
| Completion for nushell, elvish, xonsh, tcsh, oil and clink | `github.com/carapace-sh/carapace` (+ `carapace-shlex/v2` v2.1.4) | v1.18.1 | [ADR-0013](adr/0013-shell-completion-and-man-pages.md); reuses cobra's completion functions, so users install nothing else |
| Config | `github.com/knadh/koanf/v2` + `providers/env/v2` v2.0.2, `providers/posflag` v1.0.2 | v2.4.1 | [ADR-0003](adr/0003-config-koanf.md). `providers/file` v1.2.1 is not used: files are decoded with yaml v4 (node positions for file:line errors) and handed to koanf as maps |
| XDG paths | `github.com/adrg/xdg` | v0.5.3 | stable; used by aqua, syft, k9s |
| Logging | `log/slog` + `github.com/lmittmann/tint` | stdlib / v1.2.1 | zap rejected ([ADR-0004](adr/0004-logging.md)) |
| Concurrency | `golang.org/x/sync` (errgroup) | **v0.25.0** | |
| HTTP retry | `github.com/hashicorp/go-retryablehttp` | v0.7.8 | latest (2025-06-18, rechecked 2026-11-12); used by terraform, tofu, trivy. In go.mod from M10: `internal/httpx`, shared with relgap, carries the notifier requests |
| Rate limit | `golang.org/x/time` | v0.16.0 | `rate.Limiter` per account, region and service for inventory layers |
| Compression | `github.com/klauspost/compress` (zstd: `inventory --save-index *.zst`, cache files) | v1.20.4 | gzip from the stdlib for `.gz`; zstd is what whois.md names |
| Styling and tables | `charm.land/lipgloss/v2` (+ `/table`) | v2.1.1 | [ADR-0017](adr/0017-terminal-output.md). Styles and borderless tables in `internal/term`; display width from `clipperhouse/displaywidth` v0.11.0. Brings `ultraviolet`, `x/termios`, `x/windows`, `go-colorful` v1.4.1, `go-runewidth` v0.0.24, `uniseg` v0.4.7, `cancelreader` v0.2.2 and `xo/terminfo` as indirect modules, all MIT |
| Color profile | `github.com/charmbracelet/colorprofile` | v0.4.3 | the writer that keeps (`ANSI`) or strips (`NoTTY`) styles; we pass the profile ourselves and never call `Detect` |
| ANSI text | `github.com/charmbracelet/x/ansi` | v0.11.8 | display width and word wrap for prose; the version lipgloss v2.1.1 requires |
| Terminal size | `github.com/charmbracelet/x/term` | v0.2.2 | `GetSize` for the wrap width; already required by lipgloss |
| TTY | `github.com/mattn/go-isatty` | v0.0.24 | kept over `x/term.IsTerminal` because it also detects Cygwin and MSYS ptys |
| Prompts | stdlib `bufio` → `charm.land/huh/v2` later | — / v2.0.3 | [ADR-0007](adr/0007-interactive-prompts.md) |
| JSON Schema validate | `github.com/santhosh-tekuri/jsonschema/v6` | v6.0.3 | |
| JSON Schema generate | `github.com/invopop/jsonschema` | v0.14.0 | config struct → schema; test-only (the schema sync test generates `schemas/config-v1.json`) |
| YAML | `go.yaml.in/yaml/v4` | **v4.0.0** (2026-11-04) | YAML org's maintained successor of `gopkg.in/yaml.v3`. If v4.0.0 shows early bugs at M0, fall back to `go.yaml.in/yaml/v3` v3.0.6 |
| TOML | `github.com/pelletier/go-toml/v2` | v2.4.3 | |
| MCP | `github.com/modelcontextprotocol/go-sdk` | v1.8.0 | [ADR-0011](adr/0011-mcp-go-sdk.md) |

## Testing

| Concern | Module | Latest |
|---|---|---|
| Assertions | `github.com/stretchr/testify` | v1.12.1 |
| Diffs | `github.com/google/go-cmp` | v0.7.0 |
| CLI scripts | `github.com/rogpeppe/go-internal` (testscript) | v1.16.0 |
| Mocks | `go.uber.org/mock` | v0.6.0 |
| HTTP record/replay | `gopkg.in/dnaeon/go-vcr.v4` | v4.0.7 |
| In-process S3 fake | `github.com/johannesboyne/gofakes3` | v1.2.0 (test-only: state-read tests, the 500-state benchmark and writing the inventory cassette) |
| In-process AWS emulator | `github.com/sivchari/kumo` | v0.33.1 |
| Containers in tests | `github.com/testcontainers/testcontainers-go` | v0.45.0 (published 2026-11-05, still the latest on 2026-11-12; added to go.mod at M9, test-only). `TestSpec_move_2` starts `motoserver/moto:5.2.5` (pinned by digest, as in `live.yml`) and skips without Docker; it brings 45 indirect test-only modules (moby client, otel, gopsutil) and moves no module relgap shares. Floci 2.4.0 still runs as a `live.yml` service ([testing plan](../plan/testing.md)) |

## AWS, Terraform and rules

| Concern | Module | Latest |
|---|---|---|
| AWS core | `github.com/aws/aws-sdk-go-v2` · `/config` · `/credentials` · `github.com/aws/smithy-go` | v1.48.0 · v1.33.18 · v1.21.0 · v1.28.9 |
| AWS services | `service/sts` v1.52.0 · `s3` v1.114.10 · `organizations` v1.62.8 · `resourceexplorer2` v1.33.12 · `configservice` v1.74.12 · `cloudcontrol` v1.38.12 · `ec2` v1.344.3 · `iam` v1.65.0 · `route53` v1.70.10 · `dynamodb` v1.74.0 · `kms` v1.62.6 · `elasticloadbalancingv2` v1.64.0 · `cloudtrail` v1.65.12 · `s3control` v1.80.1 · `cloudformation` v1.84.0 | released together 2026-11-10 (the 3-day minimum age was waived at M5, and again for `cloudcontrol` at M6, so it matches the other service clients). `ec2`, `iam` and `route53` are new at M5, for the native inventory listers. `cloudcontrol` is new at M6, for the Cloud Control layer. `elasticloadbalancingv2` isn't imported yet. `cloudformation` (2026-11-13, on the same `aws-sdk-go-v2` v1.48.0 core) is new at M17, for the CloudFormation stack source of scan |
| Plan/schema structs | `github.com/hashicorp/terraform-json` | v0.29.0 (published 2026-10-06, still the latest on 2026-11-12). Added at M7 for drift. It brings `github.com/hashicorp/go-version` v1.9.0, the version relgap already uses (MPL-2.0). codify imports go-version directly since M8 (same version, now a direct requirement) |
| Exec terraform | `github.com/hashicorp/terraform-exec` | v0.26.0 |
| HCL read/write | `github.com/hashicorp/hcl/v2` (+ `hclwrite`) | v2.25.0 |
| cty | `github.com/zclconf/go-cty` | v1.20.0 |
| Rules | `cel.dev/cel-go` | v0.33.2 (published 2026-10-30). The project moved from `github.com/google/cel-go` at v0.32.0. Added at M6 for the ownership rules (Apache-2.0) |
| Move auto-detect | own engine in `internal/suggest` | no dependency: tfautomv v0.7.0 is a behaviour reference only (tfcensus plan ADR-0016) |

**Never import:** `hashicorp/terraform` (BSL 1.1), terragrunt `internal/...`, or OpenTofu `internal/` ([tfcensus ADR-0001](../plan/adr/0001-shell-out-to-terragrunt.md)).

## GitHub Actions (pin by commit SHA; versions as of 2026-11-09)

| Action | Latest |
|---|---|
| actions/checkout | v7.0.1 |
| actions/setup-go | v7.0.0 (or `jdx/mise-action` v5.2.7, which installs the whole mise toolchain; preferred) |
| golangci/golangci-lint-action | v9.3.0 |
| goreleaser/goreleaser-action | v7.3.0 |
| sigstore/cosign-installer | v4.1.3 |
| actions/attest | v4.2.2 |
| anchore/sbom-action | v0.24.3 |
| googleapis/release-please-action | v5.0.0 |
| github/codeql-action (SARIF upload) | v4.39.3 (bundle v2.27.4) |
| aws-actions/configure-aws-credentials | v6.3.0 (published 2026-09-15), only in the `docs/ci/drift.yml` example |
| sassdavid/tfcensus-action | v1.0.1 (published 2026-11-15), only in the `docs/ci/drift.yml` example |
| actions/dependency-review-action | v5.0.0 |
| zizmorcore/zizmor-action | v0.8.1 |
| actions/create-github-app-token | v3.4.0, in `renovate.yml`, `renovate-regen.yml` and `release-please.yml` |
| renovatebot/github-action | v46.3.13 with Renovate 44.236.2, in `renovate.yml` and `renovate-config.yml`; Renovate updates both in one PR |

Indirect modules are whatever MVS selects, except where govulncheck flags a known (even unreachable)
vulnerability: at M0, `golang.org/x/text` went from v0.14.0 to v0.43.0 and `golang.org/x/sys` from
v0.28.0 to v0.49.0 (the newest releases older than the 3-day minimum age). At M5 every indirect
module went to its latest: `golang.org/x/text` v0.44.0, `x/mod` v0.43.0, `x/tools` v0.52.0,
`go.yaml.in/yaml/v3` v3.0.6, `buger/jsonparser` v1.6.1, `agext/levenshtein` v1.2.3,
`go-viper/mapstructure/v2` v2.5.0, `cpuguy83/go-md2man/v2` v2.0.7, `knadh/koanf/maps` v0.1.3,
`pb33f/ordered-map/v2` v2.3.2, and `pb33f/go-yaml` v0.1.1 (new, required by ordered-map v2.3.2).

| Concern | Module | Version | Why |
|---|---|---|---|
| Windows console colors | `golang.org/x/sys` (`windows`) | v0.50.0 | turns on VT processing on stdout and stderr so ANSI styles render in conhost; already required by isatty |
| AWS SSO and sign-in credentials | `github.com/aws/aws-sdk-go-v2/service/sso` · `service/ssooidc` · `service/signin` | v1.39.5 · v1.44.5 · v1.13.1 | required by `config` for `sso-session`, legacy SSO and `aws login` profiles |
| CEL runtime | `cel.dev/expr` · `github.com/antlr4-go/antlr/v4` · `google.golang.org/protobuf` · `google.golang.org/genproto/googleapis/api` · `googleapis/rpc` · `golang.org/x/exp` | v0.25.1 · v4.13.1 · v1.36.10 · v0.0.0-20240826202546-f6391c0de4c7 · same · v0.0.0-20240823005443-9b4947da3948 | required by cel-go at the versions it names; new at M6, none of them in relgap's go.mod, so relgap needs no change |
| AWS SDK internals | `aws-sdk-go-v2/feature/ec2/imds` · `internal/configsources` · `internal/endpoints/v2` · `internal/v4a` · `service/internal/accept-encoding` · `service/internal/endpoint-discovery` · `service/internal/presigned-url` · `service/internal/checksum` · `service/internal/s3shared` · `aws/protocol/eventstream` | v1.20.9 · v1.5.12 · v2.8.12 · v1.5.12 · v1.13.25 · v1.13.12 · v1.14.12 · v1.11.13 · v1.20.12 · v1.7.27 | required by `config` and the service clients; `endpoint-discovery` by `dynamodb`; the last three by `s3` |

At M2 the AWS SDK (core, `config`, `credentials`, smithy-go, `sts`, `organizations`,
`resourceexplorer2`, `configservice` at the versions in the AWS table) added only the AWS modules above.
It moved no module that relgap also uses, so relgap's go.mod needed no change (`go list -m all` in both
repos, compared on 2026-11-10). The AWS modules are Apache-2.0, and `mise run lint:licenses` passes.

## Typemap sources

`mise run typemap:gen` reads two provider checkouts, not Go modules. Neither is imported or
compiled in. The generated data records each checkout's version and commit in its header, and
ships with the providers' MPL-2.0 text as `internal/typemap/data/generated.yaml.LICENSE`
([ADR-0012](adr/0012-third-party-notices.md)).

| Source | Version at M5 | Read from |
|---|---|---|
| `hashicorp/terraform-provider-aws` | 6.72.1 (unreleased, commit `ec8b6ef16c52`) | `internal/service/*/service_package_gen.go`, `names/attr_consts_gen.go`, `internal/tags/tagpolicy/tagris-terraform-mapping.hcl` |
| `hashicorp/terraform-provider-awscc` | 1.109.1 (unreleased, commit `f886b4d9fe18`) | `internal/provider/all_schemas.hcl` |

## Refresh
The checker used for this table is in the session scratchpad. Re-create it in the repo as `scripts/latest-deps.py`
(it queries `proxy.golang.org/<module>/@latest` and probes `/vN+1`), or simply run `go get -u ./... && go list -m -u all`
once go.mod exists.
