# @BarretoTech/renovate-config

Shared [Renovate](https://docs.renovatebot.com/) configuration for every repository in the Barreto Tech enterprise: the `archgate`, `jack-for-work` and `BarretoTech` organizations. It is the enterprise's only Renovate preset; `archgate/renovate-config` extends it unchanged, so repositories that still name that preset get the same rules.

## Usage

Each repository should have a `renovate.json` containing:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>BarretoTech/renovate-config"]
}
```

Repo-specific overrides can be added alongside the `extends` array.

## What's included

### Base configuration

Extends [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices), which includes:

- `config:recommended` (dependency dashboard, semantic commits, monorepo grouping)
- Pin devDependencies
- Pin Docker image digests
- Pin GitHub Action digests
- npm minimum release age of **3 days** (see below)
- Lock file maintenance, moved from weekly to the **monthly** window (see below)
- Config migration PRs

### Security hardening

- **7-day minimum release age** for all updates except npm. npm major, minor and patch updates wait **3 days**, set by a package rule in `config:best-practices`, which wins over the top-level setting. That covers the [72 hours](https://docs.npmjs.com/policies/unpublish) in which npm lets authors unpublish a new package
- **OpenSSF Scorecard** badges on PRs for supply-chain visibility
- **OSV vulnerability alerts** enabled
- **Vulnerability PRs** skip both the release-age delay **and** the monthly schedule (`schedule: ["at any time"]`), and get priority `10`
- **GitHub Actions pinned to SHA digests**: actions, reusable workflows and workflow images. Versions passed in `with:` inputs stay versions, since they cannot hold a digest
- **Major updates require dashboard approval** before PRs are created

### Noise reduction

- **One PR a month for every non-major update:** minor, patch, pin and digest updates of every manager go to a single `all non-major dependencies` PR (`renovate/all-non-major`). If it breaks the build, fix the repository on that branch rather than splitting the update
- **Lock file maintenance** is the only other monthly PR: Renovate always gives it a branch of its own
- **Security fixes** stay separate and immediate (see Security hardening)
- **Major updates** wait for dashboard approval. Once approved, they are grouped by tool or ecosystem:
  - Bun, Archgate CLI, Moon, and Proto pins by tool, so the pins for each tool update together; the Bun group also includes `@types/bun`
  - Commitlint packages, whichever manager reads them, so a workspace `package.json` and an isolated CI manifest move together
  - Docs dependencies, committed as `chore(deps)` so a docs-site bump never triggers a release
  - GitHub Actions
  - Java/Maven, .NET/NuGet, Python, Go module, and Ruby/Bundler dependencies, one PR per ecosystem
- **Schedule:** PRs, lock file maintenance included, created **only on the last Sunday of the month** (Sunday between the 25th and 31st, before 6am Europe/Oslo)
- **Automerges** are batched into the same monthly window
- **Rate limited:** max 20 concurrent PRs, no per-hour cap (so the full monthly batch can land in one run)

### Custom managers

| File | Pins tracked by the preset's regex managers |
| --- | --- |
| `.prototools` | Zizmor, Stripe CLI, and Archgate CLI versions; tagged `github://archgate/proto-plugin@v…` references; release URLs of the Barreto Tech Stripe and Zizmor Proto plugins (`…/releases/download/v…/plugin.toml`) |
| `.archgate/version` | Archgate CLI version |
| `.moon/workspace.yml` | Moon version in `versionConstraint` |
| `.moon/toolchains.yml` | Proto version in `proto.version` |
| `.github/workflows/*.yml` and `*.yaml` | `proto-version` passed to `titon/setup-toolchain`, or to its old name `moonrepo/setup-toolchain` |

Renovate's built-in [Proto manager](https://docs.renovatebot.com/modules/manager/proto/) handles supported tools in `.prototools`, including Bun, GitHub CLI, Node.js, npm, Moon, and Proto. The native `bun` and `npm` managers share a `package.json` extractor that handles `engines.bun`. The preset does not extract those pins a second time. The native GitHub Actions manager also reads the action's `proto-version`; that copy is turned off, so the regex manager alone updates it with the other Proto pins. Untagged Archgate plugin references and version aliases such as `latest` are not updated by the custom managers.

### Ignored paths

- **Archgate rule fixtures** under `.archgate/fixtures/` are ignored, at any depth. They are written to pass or to violate a rule, so Renovate neither lists nor updates them.
- The `config:best-practices` ignore list (`node_modules`, `bower_components`, `vendor`, `examples`, `__tests__`, `test`, `tests`, `__fixtures__`) is repeated in `default.json`, because Renovate replaces `ignorePaths` and does not merge it. NuGet keeps its shorter list, which leaves test projects updatable.

A repository that sets its own `ignorePaths` replaces this whole list and must repeat the entries it still wants, `**/.archgate/fixtures/**` included.

## Overriding for a specific repo

Add `packageRules` or `ignorePresets` in the repo's own `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>BarretoTech/renovate-config"],
  "packageRules": [
    {
      "description": "Repo-specific rule",
      "matchPackageNames": ["some-package"],
      "automerge": false
    }
  ]
}
```

## Presets reference

| Preset | Purpose |
| --- | --- |
| `config:best-practices` | Recommended + security defaults |
| `security:openssf-scorecard` | Supply-chain scorecard badges |
| `:approveMajorUpdates` | Dashboard gate for major bumps |
| `:enableVulnerabilityAlerts` | Vuln alert PRs |
| `:automergeRequireAllStatusChecks` | All CI must pass before automerge |
| `:rebaseStalePrs` | Keep PRs up to date with base |
| `:timezone(Europe/Oslo)` | Schedule timezone |
| `:gitSignOff` | Add DCO sign-off line to commits |

To opt out of the monthly schedule for a specific repo, override `schedule` and `automergeSchedule` in the repo config.
