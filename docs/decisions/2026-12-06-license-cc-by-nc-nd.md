# License the platform under CC BY-NC-ND 4.0

- **Date:** 2026-12-06
- **Status:** Accepted

## Context

The root `LICENSE.md` was a dual license: Apache 2.0 for non-commercial use, plus a commercial
license from the copyright holder. `services/api/LICENSE` and `services/portal/LICENSE` were plain
Apache 2.0 ([2026-10-27 ADR](2026-10-27-relicense-portal-apache-2.md)), and the `digitaltwins`
package on PyPI declared `Apache-2.0`. So the repository carried two sets of terms, and the
"non-commercial" limit in the root file was an extra condition on top of Apache 2.0, which
Apache 2.0 itself doesn't contain.

The project team decided to move the whole repository to the Creative Commons
Attribution-NonCommercial-NoDerivatives 4.0 International license (CC BY-NC-ND 4.0).

## Alternatives Considered

### Option A: Keep the current dual license
- Pros: no change; keeps a path to commercial licensing; Apache 2.0 is a software license.
- Cons: two sets of terms in one repository; the non-commercial limit sits awkwardly on Apache 2.0.

### Option B: CC BY-NC-ND 4.0 with a commercial-license preamble
- Pros: one standard license text for non-commercial use; keeps a stated commercial path.
- Cons: the preamble adds terms of our own on top of a standard license.

### Option C: CC BY-NC-ND 4.0 only
- Pros: one standard, unmodified license text for the whole repository.
- Cons: Creative Commons advises against its licenses for software; no stated commercial path;
  NoDerivatives forbids sharing modified versions.

## Decision

Option C. `LICENSE.md`, `services/api/LICENSE` and `services/portal/LICENSE` hold the verbatim legal
code from <https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.txt>, and
`services/api/pyproject.toml` declares `CC-BY-NC-ND-4.0`. This supersedes the 2026-10-27 ADR.

## Consequences

- Anyone may copy and share the platform, unmodified and with attribution, for non-commercial use.
  They may adapt it for their own use but may not share the adapted version.
- Commercial use has no stated path in the repository. It needs separate permission from the
  copyright holders.
- Public forks carrying changes, and pull requests built on them, are modified versions. How
  inbound contributions are licensed (e.g. a contributor agreement) is not settled by this change.
- Code and PyPI releases published before this change stay available under the terms they were
  released with; history is not rewritten.
- Third-party files keep their own licenses, e.g. `services/airflow/docker-compose.yml` (Apache 2.0, ASF).
- The copyright holders must agree to the change. That agreement is not recorded in the repository.
