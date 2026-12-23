<!-- PROJECT SHIELDS -->

[![Issues](https://img.shields.io/github/issues/bcgov/renovate-config)](/../../issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/bcgov/renovate-config)](/../../pulls)
[![License](https://img.shields.io/github/license/bcgov/renovate-config.svg)](LICENSE)
[![Lifecycle](https://img.shields.io/badge/Lifecycle-Stable-339999)](https://github.com/bcgov/repomountie/blob/master/doc/lifecycle-badges.md)

# Mend Renovate - Automatic Dependency Updates

## Why Use Renovate?

**Dependency updates are a leading cause of security incidents, outages, and technical debt.** Renovate automates this critical maintenance task, saving your team time and reducing risk.

**What you get with this shared configuration:**
- **Security:** Global pinning to SHAs/digests for supply chain security
- **Efficiency:** Grouped PRs by ecosystem (JS/TS, Python, Java, Actions, Docker, etc.)
- **Automation:** Automerge enabled across updates once CI checks pass (database major updates excluded)
- **Management:** Dependency dashboard for tracking
- **No immortal PRs:** Closed PRs are not recreated
- **Smart timing:** Minimum release age (7 days) to avoid just-published breaking changes
- **Language-specific grouping:** Optimized rules for each ecosystem
- **GitHub Actions policy:** actions/docker/github orgs unpinned, all others pinned

> **Adopting this configuration means your team is following bcgov and NRIDS best practices for dependency management, supply chain security, and automation.**

## Quick Start

1. **Enable Mend Renovate** for your repository:
   - **BCGov:** Request installation via the [CITZ Service Desk](https://citz-do.atlassian.net/servicedesk/customer/portal/2).
   - **Other orgs:** Use the [Mend Renovate GitHub App](https://github.com/apps/renovate).

2. Once approved a **PR will be sent with a configuration file** like the [one in this repo](./renovate.json).

3. **Merge the PR or create your own renovate.json file.** Renovate will scan your repo and open PRs for outdated dependencies.

That's it! Renovate will automatically keep your dependencies up to date and secure.

## Common Myths & Objections

- *"Updating dependencies will break my build."* Most updates are safe, grouped, and automerged. Renovate makes it easy to review and test changes before merging.
- *"It's too much work."* Renovate automates the heavy lifting. You only need to review grouped PRs - far less work than dealing with large, overdue upgrades.
- *"We don't have time."* Regular small updates are much less disruptive than rare, major upgrades. Proactive maintenance saves time and reduces risk.

## FAQ

**Q: What if a dependency update breaks my build?**
- Best practice: adapt your code/config to support updated dependencies. Ignore only as a temporary measure.

**Q: How do I customize the config?**
- Add custom rules after the `extends` line in your `renovate.json`. See the [Renovate docs](https://docs.renovatebot.com/configuration-options/).

**Q: How do I get help?**
- See [Contributing](#contributing) or open an [issue](https://github.com/bcgov/renovate-config/issues).

## Version Control

**Use Versioned Releases (Calendar Versioning):**
```json
{
  "extends": ["github>bcgov/renovate-config#2026.4.0"]
}
```
- **Curated releases** (month segment reflects the release month) - published on demand when meaningful configuration or security updates land, avoiding downstream PR churn.
- **CalVer** (`YYYY.M.Patch` or `YYYY.MM.Patch`). The pin manager compares the numeric parts, so `2026.09.24` is newer than `2026.9.9` and equal to `2026.9.24`.
- **Always specify a third segment** (e.g., `.0` for the initial release) so the pin manager can compare versions and open downstream updates.

**Testing Only (Not Recommended for Production):**
```json
{
  "extends": ["github>bcgov/renovate-config"]
}
```
Warning: Latest changes from main branch - may include breaking updates.
Warning: Use only for internal testing and development projects.

**Migration & Auto-Updates:**
**Three-Segment Standard**: All releases are published as `YYYY.Month.Patch` (e.g., `2025.10.1`, `2026.4.0`).
**Seamless Propagation**: With three numeric segments, Renovate detects newer releases, including tags with a zero-padded month, and opens pull requests to update repository pins.

## Configuration Architecture & Files

| File | Purpose |
|------|---------|
| `renovate.json` | Entry point for downstream repositories referencing this configuration. |
| `default.json` | The single consolidated Renovate preset containing all shared configuration rules. |

### Why We Use a Single `default.json`

Renovate's preset lookup requires a single, consolidated configuration file:

1. **Hardcoded Lookup:** When downstream configurations extend `github>bcgov/renovate-config#<version>` (omitting a specific file path), Renovate's resolver hardcodes the lookup specifically to `default.json`. We cannot rename the file to `default.jsonc` or `default.json5` without forcing all downstream repositories to explicitly update their `extends` targets.

### Why Comments Are Safe in `default.json`

Although standard JSON does not support comments, **Renovate parses all `.json` configuration and preset files through a JSONC-compliant parser (`jsonc-weaver`) as its primary code path.**
Lines starting with `//` are safely stripped during Renovate's ingestion process.

---

## Configuration Sections Breakdown

> [!IMPORTANT]
> **Note for Contributors & AI Agents:** All configuration lives in `default.json`. Do not add nested preset files.

The `default.json` file is structured into the following sections using comment dividers:

### Core Renovate Config & Global Policies
Configures automerge and vulnerability alert priorities.

### Infrastructure & Container Orchestration
Consolidates and groups updates for infrastructure managers and GitHub Actions:
- **Managers covered:** Terraform, Dockerfile, Kubernetes, Helm, and Docker Compose.
- **Actions:** Groups updates into a single `infrastructure updates` PR to reduce noise.
- **GitHub Actions:** Groups all GitHub Actions updates (including major upgrades) into a single `github actions` PR.
- **Database Safety:** Database major updates get their own PR and never automerge; migrate the data before merging.

### Java & JVM Ecosystem
- **Pinning:** Globally pins all digests and SHAs for Maven and Gradle dependencies to guarantee supply chain security.
- **Grouping:** Combines Maven and Gradle non-major updates into a single `java dependencies` PR. Also groups Spring Framework updates.

### JavaScript, TypeScript & Node.js Ecosystem
- **Pinning:** Enforces SHA/digest pinning for package managers (`npm`, `bun`). Renovate's `npm` manager also covers Yarn and pnpm.
- **Grouping:** Consolidates non-major updates into a single `node dependencies` PR.
- **Framework Bundles:** Automatically groups related library updates to prevent compilation errors (e.g., `@angular/*`, NestJS ecosystem, Vite, React Redux, Playwright, `@mui/*`, and frontend linters/Prettier/ESLint).
- **Corepack:** Node.js 25+ no longer bundles Corepack, so `corepack@X.Y.Z` pins in Dockerfiles, GitHub Actions workflows, and `action.yml` files are upgraded and grouped with non-major Node.js runtime updates in the `node runtime` PR.

### Python Ecosystem
- **Pinning:** Pin digests/SHAs for Python package managers (`pip_requirements`, `pip_setup`, `pipenv`, `poetry`, `pep621`, `pip-compile`). Renovate's `pep621` manager also covers uv.
- **Grouping:** Consolidates non-major dependencies into a single `python dependencies` PR.
- **Python version:** Groups the interpreter version, base images and the project's Python constraint (Poetry `python`, or `requires-python` with a committed `uv.lock` or `pdm.lock`) into a single `python runtime` PR. Constraint ranges are widened (e.g. `>=3.13,<3.15` to `>=3.13,<3.16`), not replaced.
- **Library Bundles:** Automatically groups related library updates for common Python stacks (e.g., FastAPI/Starlette/Uvicorn, Pytest/coverage/mock, SQLAlchemy/Alembic/SQLModel, Boto3/Botocore, Pydantic, AI/ML libraries like HuggingFace and LangChain, and Python linters like Ruff/Black/Flake8).

## Contributing

**Be respectful and constructive.** Open an [issue](https://github.com/bcgov/renovate-config/issues) for questions, problems, or suggestions. Submit PRs for improvements.

See [docs/MAINTAINING.md](docs/MAINTAINING.md) for validation, release, canary rollout, and health check procedures, and [docs/adr/](docs/adr/) for architecture decision records.

**For urgent matters:** Use GitHub issues to ensure visibility and response.

# Security Policy: Dependency Updates & Vulnerability Alerts

This policy covers how teams should handle automated dependency updates from **Renovate** and vulnerability alerts from **CodeQL** and **Trivy** via GitHub Security Alerts.

## Security Sources Overview

| Source | Type | What It Does |
|--------|------|--------------|
| **Renovate** | Dependency update PRs | Detects outdated dependencies and opens PRs to update them |
| **CodeQL** | Static analysis alerts | Identifies security vulnerabilities in your source code (injections, XSS, etc.) |
| **Trivy** | Container/IaC/dep alerts | Scans Docker images, IaC files, and dependencies for known CVEs and misconfigurations |

## Triage Priority Matrix

| Severity | Renovate PR | CodeQL Alert | Trivy Alert | Response Target |
|----------|-------------|--------------|-------------|-----------------|
| **Critical** | CVE with active exploit or RCE | Injection, auth bypass, hardcoded secrets | OS/package CVE with known exploit | **24 hours** |
| **High** | Major version with security fix | Unsafe deserialization, path traversal | High-severity OS/package CVE | **1 week** |
| **Medium** | Minor version with security fix | Weak crypto, missing input validation | Medium-severity findings | **2 weeks** |
| **Low** | Patch update, no known CVE | Code quality, informational | Low-severity findings | **Next sprint** |

## Handling Renovate Dependency PRs

### Routine Updates (Automerge Enabled)

Renovate is configured with `automerge: true` globally. All dependency updates (patch, minor, and major) will automerge once required CI checks and branch protection rules pass.

**Action:** Let automerge handle these as long as CI tests pass.

### PRs Requiring Review

The following updates do not automerge and require manual review:

- **Database image updates** — major updates never automerge (`automerge: false`); migrate data first.
- **Repositories without auto-merge** — if GitHub auto-merge is disabled in repo settings, all PRs remain open for manual review and merge.

### Disabling Automerge for Major Updates

If your repository requires manual review for major version upgrades, add this package rule to your `renovate.json`:

```json
{
  "packageRules": [
    {
      "description": "Disable automerge for major updates",
      "matchUpdateTypes": ["major"],
      "automerge": false
    }
  ]
}
```

### Opting In: Unstick Digest PRs Pending on `renovate/stability-days`

Digest and pinDigest updates (e.g. GitHub Actions SHA pins) can sit on a pending `renovate/stability-days` status forever because of an upstream Renovate bug ([renovatebot/renovate#45236](https://github.com/renovatebot/renovate/issues/45236), see [#457](https://github.com/bcgov/renovate-config/issues/457)). The shared preset does **not** change this behaviour for you; each team decides for itself. To opt in, add this rule after the `extends` line in your `renovate.json`:

```json
{
  "packageRules": [
    {
      "description": "Opt-in workaround for renovatebot/renovate#45236: don't hold digest updates on a missing release timestamp. Remove once the upstream fix lands.",
      "matchUpdateTypes": ["digest", "pinDigest"],
      "minimumReleaseAgeBehaviour": "timestamp-optional"
    }
  ]
}
```

Trade-off: digests with no timestamp at all (e.g. unversioned tags like `latest`) are no longer held by `minimumReleaseAge`. Add `"matchManagers": ["github-actions"]` to limit the rule to Actions pins. See [ADR-0003](docs/adr/0003-digest-timestamp-optional-workaround.md).

### Review Checklist for Renovate PRs

1. **Read the PR description** — Renovate includes release notes, changelog links, and upgrade guides
2. **Check CI status** — ensure tests pass before merging
3. **Review breaking changes** — for major bumps, read the migration guide
4. **Merge during low-risk windows** — avoid merging large updates on Fridays or before deployments
5. **Verify after merge** — confirm the application deploys and runs correctly

### When to Pin or Block an Update

Use `packageRules` in your `renovate.json` to:

- **Block** a specific version if it introduces regressions:
  ```json
  {
    "packageRules": [
      {
        "matchPackageNames": ["some-package"],
        "matchCurrentVersion": ">=3.0.0",
        "enabled": false
      }
    ]
  }
  ```
- **Pin** to a specific version temporarily while waiting for a fix upstream

> **Best practice:** Blocking or pinning should be temporary. Always include a comment or linked issue explaining why.

## Handling CodeQL Alerts

1. Open **GitHub > Security > Code Scanning Alerts**
2. Triage each alert using the priority matrix above
3. For valid findings:
   - Fix the code and push a commit that closes the alert
   - Reference the alert number in your commit message
4. For false positives:
   - Dismiss with a reason in the GitHub UI
   - Document the dismissal rationale

## Handling Trivy Alerts

1. Open **GitHub > Security > Vulnerability Alerts** or check the Trivy workflow output
2. **Container image CVEs:**
   - Update the base image in your Dockerfile
   - Renovate will handle automated updates for pinned base images
3. **Dependency CVEs:**
   - Update the dependency (Renovate may already have a PR open)
   - If no fix is available, assess whether the vulnerability is exploitable in your context and add a suppression if appropriate
4. **IaC misconfigurations:**
   - Fix the Terraform/Kubernetes/Helm configuration
   - Consult the Trivy documentation for remediation guidance

## Dependency Dashboard

Renovate maintains a **Dependency Dashboard** issue in each repository. Use it to:

- See all pending updates at a glance
- Trigger updates on-demand (check the checkbox to force-create a PR)
- Track which updates are awaiting approval vs. automerge

## Key Renovate Configuration Settings

These settings in the shared config affect security posture:

| Setting | Value | Purpose |
|---------|-------|---------|
| `:enableVulnerabilityAlerts` | Enabled | Renovate creates PRs in response to GitHub vulnerability alerts |
| `minimumReleaseAge` | 7 days | Avoids adopting newly published (potentially compromised) packages immediately |
| `prConcurrentLimit` | 5 | Limits open PRs to reduce noise while maintaining coverage |
| `automerge` | true | Updates merge automatically when CI passes (database major updates excluded) |

## Escalation

If you encounter:

- A **critical CVE** with no available fix — open an issue in your repository and tag your security team
- A **Renovate configuration problem** — open an issue in [bcgov/renovate-config](https://github.com/bcgov/renovate-config/issues)
- A **supply chain compromise suspicion** — immediately pin the affected dependency and contact your organization's security team

## References

- [Renovate Documentation](https://docs.renovatebot.com/)
- [GitHub CodeQL Documentation](https://codeql.github.com/docs/)
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)
- [bcgov/renovate-config](https://github.com/bcgov/renovate-config)


## License

[Apache-2.0](LICENSE)
