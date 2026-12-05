# License the platform under CC BY-NC-ND 4.0

Status: active

Branch: chore/license-cc-by-nc-nd

## Context

The root `LICENSE.md` is a dual license: Apache 2.0 for non-commercial use, plus a commercial
license from the copyright holder. `services/api/LICENSE` and `services/portal/LICENSE` are plain
Apache 2.0, and the `digitaltwins` package on PyPI declares `Apache-2.0`.

The project is moving to the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0
International license (CC BY-NC-ND 4.0), using the verbatim legal code from
<https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.txt>, with no commercial-license
preamble. This reverses
[the 2026-10-27 ADR](../../decisions/2026-10-27-relicense-portal-apache-2.md), so a new ADR records it.

## Steps

1. Replace `LICENSE.md`, `services/api/LICENSE` and `services/portal/LICENSE` with the verbatim
   CC BY-NC-ND 4.0 legal code.
2. Set `license = "CC-BY-NC-ND-4.0"` (SPDX) in `services/api/pyproject.toml`.
3. Update the docs that describe the license: the README badge and License section,
   `CONTRIBUTING.md`, and the License section and badge text in `services/api/README.md`.
4. Add the ADR, mark the 2026-10-27 ADR as superseded, and update its link in
   `services/portal/README.md`.

## Decisions

- All three license files change, not only the root one, so the repository carries one license.
- No commercial-license preamble: `LICENSE.md` holds only the CC legal code.
- ADR: [License the platform under CC BY-NC-ND 4.0](../../decisions/2026-12-06-license-cc-by-nc-nd.md).
