# Automated quality and security

GitHub Actions runs the `Quality` and `Security` workflows for pull requests into `main`, pushes to `main`, and manual runs. Security also runs weekly on Monday at 03:23 UTC (11:23 Singapore time), once the workflow is on the default branch. Dependency advisory databases change over time; a later run can fail without a source change.

## Checks and failure conditions

| Check name | What fails the check |
|---|---|
| Backend tests and lint | Ruff findings, failing pytest cases, dependency conflicts, or installation errors |
| Frontend tests and build | Invalid dependency trees, ESLint discovery/rule regressions, TypeScript, Vitest, installation, or build errors |
| API contract and workflow validation | Invalid API/docs or tracked-file hygiene, actionlint errors, Terraform formatting/schema/mock-test failures, or unexcepted high/critical infrastructure findings |
| PostgreSQL and Compose smoke | Development/production image or startup failures, schema/seed drift, TLS/header/cookie/workflow failures, or incorrect database/runtime restrictions |
| Python static analysis | Bandit findings with severity and confidence both medium or higher |
| Python dependency audit | Any known advisory in the development, production runtime, or scanner lock, or incomplete dependency collection |
| Frontend dependency audit | Moderate, high, or critical advisories, or an audit/registry error; low findings remain visible in the job log |
| Repository secret scan | Any Gitleaks detection across all fetched Git history; output is fully redacted |
| Container scan (api) | High or critical vulnerabilities, including unfixed findings, or build/scan errors in either API image variant |
| Container scan (frontend) | The same gate for both frontend development and production images |
| Container scan (db) | The same gate for the derived PostgreSQL image |

No check uses `continue-on-error`, an advisory ignore list, or an unfixed-vulnerability exclusion. A failed scanner or database download fails its check rather than reporting a clean scan.

## Pipeline trust boundary

- Workflows run on disposable GitHub-hosted Ubuntu runners with `contents: read`. They use `pull_request`, without privileged `pull_request_target` execution.
- Actions are pinned to full commit IDs, with release versions beside each pin. Checkout does not persist its credential.
- actionlint 1.7.12, Gitleaks 8.30.1, Trivy 0.76.1, and Terraform 1.17.1 archives are checked against committed SHA-256 digests before execution. The AWS provider is pinned to 6.71.0 with its signed registry checksums locked for Linux and Windows. Python scanner dependencies are fully version-pinned in [requirements-security.txt](../scripts/requirements-security.txt).
- Jobs have timeouts, and a newer update cancels outdated checks for the same PR. The container matrix completes each service independently so all results are visible.
- The Compose job generates and masks random local credentials for each run. It creates no `.env` file, uses no repository secrets or AWS identity, and removes its containers, network, and database volume afterward.
- Application images are built for tests and scanning. They are not published or deployed.

The Compose smoke test checks the UI response and exercises JSON requests through Vite's same-origin proxy. It verifies PostgreSQL readiness, migrations, seed idempotence, session login/logout, missing-CSRF rejection, viewer write rejection, analyst status changes, stale-version rejection, notes, and audit history. It is an HTTP integration test. The separate frontend test suite verifies rendering and interactions, including HTML-like text staying inert.

The same required job also builds the production variants, initializes a disposable TLS database through an explicit admin service, and runs the workflow through a temporary HTTPS edge. Additional assertions cover certificate trust, Secure cookies, CSP/headers, static asset cache policy, Host rejection, actual runtime PostgreSQL ACL denials, TLS usage, UID/capabilities/mount flags/no-new-privileges, and loopback binding. Credentials and keys are generated outside Git, masked in CI, and discarded with the runner. The public RDS CA snapshot is checksum/expiry validated. See [production image verification](production-images.md).

## Image maintenance

The API uses Python 3.12 on Alpine 3.24 and the application lock. All three Dockerfiles apply available Alpine package updates. The frontend removes npm after its locked install and starts Vite directly with Node. PostgreSQL starts directly as its existing `postgres` user; its unused `gosu` helper and embedded Go runtime are removed. The other services also run as non-root users.

The PostgreSQL 18 named volume mounts at `/var/lib/postgresql`, matching its versioned data layout. Do not point a populated older-major database volume at a new major version without a backup and migration plan.

The production API installs only its locked runtime dependencies and application wheel, then removes pip/build artifacts. It runs Gunicorn without a management socket or startup migrations. The production frontend copies compiled assets into Alpine Nginx, writes only temporary configuration/PID/cache files, and ships no Node/npm/source tree. Required API/frontend scan jobs build and scan both variants under their existing names. No registry publication is performed.

Base image tags and OS repositories receive security updates. Application packages, actions, and scanner versions are pinned, but complete image bit-for-bit reproducibility is not claimed. CI builds with `--pull` and scans the resulting images. Any future digest pinning must include a process for updating and rescanning those digests.

## Local reproduction

Use the backend virtual environment and run these commands from `backend/`:

```text
python -m pip install -r requirements.lock
python -m pip install --no-deps --no-build-isolation -e .
python -m pip check
python -m ruff check --config pyproject.toml src tests start_dev.py ../scripts
python -m pytest -q
```

From `frontend/`, run `npm ci`, `npm ls`, `npm run lint`, `npm run lint:config`, `npm run typecheck`, `npm test`, `npm run build`, and `npm audit --audit-level=moderate`.

From the repository root, use a separate activated Python 3.12 virtual environment for scanner dependencies:

```text
python -m pip install -r scripts/requirements-security.txt
python scripts/validate_contract.py
python -m bandit -r backend/src scripts backend/start_dev.py -ll -ii
python -m pip_audit --strict --disable-pip --no-deps -r backend/requirements.lock
python -m pip_audit --strict --disable-pip --no-deps -r backend/requirements-production.lock
python -m pip_audit --strict --disable-pip --no-deps -r scripts/requirements-security.txt
```

Install the workflow-pinned versions of actionlint, Gitleaks, and Trivy using the official release archives and digests in the workflows. Run `actionlint`, `gitleaks git --redact=100 --log-opts="--all" .`, and the same `trivy image` command as CI against locally built images.

For the integration test, start a **disposable** Compose stack using the [local setup](../README.md). Run `docker compose exec -T api flask --app tracker:create_app db check`, then `python scripts/smoke_test.py`. The script creates two synthetic accounts and one finding, then adds a status change, note, and audit records. It is intended for a database that can be discarded after testing.

For the production variants, follow the separate [HTTPS reproduction steps](production-images.md); do not run the fixture's administrative helper against live data. Both stacks are removed by CI cleanup.

## Dependency remediation and exceptions

### Patched development dependency: minimatch

On 2026-10-31, npm reported 12 moderate dependency findings associated with one root advisory, [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249). They originated from `minimatch` 10.2.6 in the ESLint/TypeScript lint dependency graph. The advisory describes potential denial of service from crafted glob patterns and is patched in 11.0.1. The current upstream consumers still request version 10.

The frontend pins `minimatch` 11.0.9 through an override limited to requests matching `^10.2.2`. The reviewed consumers in the lock are ESLint, `@eslint/config-array`, and `@typescript-eslint/typescript-estree`; the override remains confined to development dependencies and is not included in the built React assets. The 11.0.9 update also refreshes `@isaacs/nonrecursive-glob-match`.

Compatibility review covered the [version 11 changes](https://github.com/isaacs/minimatch/compare/v10.2.6...v11.0.1) and each installed consumer's call sites. They use `Minimatch.match()` or the `minimatch()` function; they do not use removed APIs such as `makeRe()`, `matchOne()`, or `AST`. Version 11 supports the project's Node 24 runtime. The lint regression check verifies that all 13 current TypeScript source/config files are discovered, build and coverage output stay ignored, and a TypeScript lint violation is reported. CI runs this check and `npm ls` on Linux; both also pass locally on Windows.

A clean locked install, lint, typecheck, all 10 frontend tests, and the production asset build passed. The complete npm audit returned **zero vulnerabilities** on 2026-10-31. CI now rejects moderate advisories as well as high and critical ones.

On 2026-12-02, the frontend lock was updated to address current advisories in `cross-spawn`, `minimatch`, and `ws`; npm audit then reported zero vulnerabilities. The major-version minimatch override was re-reviewed against this repository's lint configuration on that date. Review it after lint dependency or pattern changes and inspect any new consumers before retaining it.

### Bandit B104: development-container bind

`backend/start_dev.py` has one targeted `# nosec B104` for the fixed `0.0.0.0` development bind. The process must accept requests from the frontend container. Compose publishes the API only to host loopback, and this entrypoint is not suitable for a public deployment. No other Bandit rule is disabled. Reviewed 2026-12-02; review again before any deployment or by **2027-02-28**, whichever comes first.

## Review and merge settings

The active [Protect main ruleset](https://github.com/Mikarl-ops/cloud-security-findings-tracker/rules/26267100) was verified on 2026-10-31. It targets only `refs/heads/main`, requires a pull request, requires the eleven checks above from GitHub Actions, and requires the branch to be up to date before merging. It blocks force pushes and deletion, requires review conversations to be resolved, and has no bypass actors. The required approving-review count is zero so a solo maintainer can merge; the agent still needs the owner's explicit merge approval.

The importable configuration is recorded in [main.json](../.github/rulesets/main.json). Editing that file alone does not update GitHub settings: an administrator must review and apply the change, then verify the live rule. Keep the check names and GitHub Actions integration ID consistent with the workflows.

Dependabot proposes weekly action, npm, backend Python, and scanner dependency updates. Python update PRs must keep `pyproject.toml` and the complete `backend/requirements.lock` consistent; Dependabot is not a substitute for regenerating and reviewing that custom lock. Rerun audits and tests for dependency updates. Scanner requirements are similarly resolved in a clean environment and frozen in full.

## Infrastructure validation

The existing required `API contract and workflow validation` job also runs Terraform fmt, initialization with -backend=false and a read-only provider lock, schema validation, seven mocked plan tests, and Trivy configuration scanning. No additional check name or branch-rule change is required. The job has no AWS credentials, OIDC permission, live provider plan, apply, or publication step.

The tests exercise default deployment rejection, private data/task boundaries, immutable images, restricted ingress and execution permissions, rejection of broad CIDRs and duplicate AZs, and the task-activation allowlist requirement. All runs use the mocked AWS provider. Synthetic fixture inputs support static scanning without a real account, certificate, or image.

Trivy first reports all severities, then fails on high/critical infrastructure findings. Two resource-specific inline exceptions were reviewed on 2026-12-02 and now expire on **2027-02-28**: the intentionally internet-facing HTTPS ALB edge, which has no clients allowed by default and requires an explicit narrow CIDR allowlist, and SSE-S3 on the ALB log bucket, the only encryption mode AWS supports for ALB access-log delivery. Reasons, controls, impact, and pre-deployment review requirements are in [ADR 0003](decisions/0003-optional-ecs-foundation.md). There is no global IaC exclusion or vulnerability-advisory ignore list. The low-severity AWS-0089 log-destination bucket finding remains visible and is recorded in the same ADR.

Use the [Terraform reproduction commands](../infra/terraform/README.md) locally. Downloads of uncached tools/providers/policies need internet access, but AWS credentials and AWS service calls are unnecessary. Mocked plans and scanners cannot prove regional service availability, live IAM behavior, production-image behavior, or teardown; see the [deployment guide](deployment.md).

## References

- [GitHub Actions security](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [actionlint](https://github.com/rhysd/actionlint)
- [Bandit command reference](https://bandit.readthedocs.io/en/latest/man/bandit.html)
- [pip-audit](https://github.com/pypa/pip-audit)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [Trivy](https://trivy.dev/)
- [Official PostgreSQL image and volume layout](https://hub.docker.com/_/postgres)
