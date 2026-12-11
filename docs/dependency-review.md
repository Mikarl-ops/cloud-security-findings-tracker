# Dependency review: 2026-12-11

## Current state

All dependency PRs reviewed in this project are merged. GitHub had no open dependency PRs or remote branches on 2026-12-11. The dependency baseline reviewed here is `main` at [`d09c4d8`](https://github.com/Mikarl-ops/cloud-security-findings-tracker/commit/d09c4d8e5ab69d5608fa83b56280ba9978f8d346), before the documentation-only PR #34.

PRs [#5](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/5), [#6](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/6), [#7](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/7), [#8](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/8), [#9](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/9), [#19](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/19), [#21](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/21), and [#22](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/22) were merged on 2026-12-04. The subsequent update set and scanner audit fix were:

| PR | Update | Result |
|---|---|---|
| [#24](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/24) | `actions/setup-node` 7.1.0 → 7.2.0 | Merged; required checks passed. |
| [#25](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/25) | `globals` 17.13.0 → 17.15.0 | Merged after the scanner lock audit issue was corrected; required checks passed. |
| [#26](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/26) | `@testing-library/jest-dom` 7.0.1 → 8.0.0 | Merged; required checks passed. |
| [#27](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/27) | `certifi` 2026.10.23 → 2026.11.20 | Merged; required checks passed. |
| [#28](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/28) | `@types/react` 19.3.0 → 19.3.3 | Merged; required checks passed. |
| [#29](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/29) | `PyYAML` 6.0.3 → 6.0.4 | Merged; required checks passed. |
| [#30](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/30) | `CacheControl` 0.14.4 → 0.15.0 | Merged; required checks passed. |
| [#31](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/31) | Vite 8.3.5 → 8.4.1 | Merged; required checks passed. |
| [#32](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/32) | ESLint 10.13.0 → 10.16.0 | Merged; required checks passed. |
| [#33](https://github.com/Mikarl-ops/cloud-security-findings-tracker/pull/33) | Scanner `filelock` 4.2.10 → 4.3.3 | Separate audit fix; merged with required checks passing. |

The repository requires checks against the current base. The PRs were refreshed and merged sequentially so earlier dependency changes stayed in the merge base for later PRs. Each refreshed PR passed all 11 required checks before it was merged.

## Current locked versions

The frontend lock currently includes jest-dom 8.0.0, globals 17.15.0, jsdom 30.1.3, Vite 8.4.1, ESLint 10.16.0, and `@types/react` 19.3.3. The `minimatch` override is 11.0.9, and `cross-spawn` is locked at 7.1.2.

The scanner environment in `scripts/requirements-security.txt` pins CacheControl 0.15.0, certifi 2026.11.20, filelock 4.3.3, platformdirs 4.14.5, py-serializable 2.2.0, and PyYAML 6.0.4.

## Follow-ups

- The project `.nvmrc` specifies Node 24.22.1. The local installation was aligned from Node 24.11.0 to 24.22.1 on 2026-12-11. jsdom 30 requires `^22.22.2 || ^24.15.0 || >=26.0.0`; local frontend checks can now use the pinned runtime, though they have not been rerun as part of this update. CI used a compatible Node 24 release.
- The browser walkthrough remains separate release work; the hosted Compose checks and Chromium walkthrough were performed in different environments. See the [release checklist](release-checklist.md).
- Review the minimatch override after lint dependency or pattern changes.
- Review the development-bind and Terraform scanner exceptions by 2027-02-28 or before live exposure, as applicable. See the [CI and security policy](ci-security.md).
