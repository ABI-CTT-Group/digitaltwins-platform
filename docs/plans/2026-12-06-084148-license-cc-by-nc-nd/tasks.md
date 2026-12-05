# Tasks: License the platform under CC BY-NC-ND 4.0

Plan: [plan.md](plan.md)

- [x] 1. Replace the three license files (`sha256sum LICENSE.md services/api/LICENSE services/portal/LICENSE` all print the hash of the downloaded legalcode.txt)
- [x] 2. Set the SPDX id in `services/api/pyproject.toml` (an sdist built in a throwaway container has `License-Expression: CC-BY-NC-ND-4.0` in `PKG-INFO`)
- [x] 3. Update README, CONTRIBUTING and the api README (`git grep -niE 'apache license|dual.licen' -- README.md CONTRIBUTING.md services/api/README.md` prints nothing)
- [x] 4. Add the ADR, supersede the 2026-10-27 ADR, update the portal README link (`make docs-check` passes)
- [ ] 5. Close out: `Status: done` in plan.md, remaining tasks ticked, Handoff cleared

## Handoff

- Stopped at: steps 1–4 committed and pushed. Next: open the draft PR; step 5 closes the plan in its last commit.
- Blocked on: licensing review (contributions under NoDerivatives, commercial path, copyright holders' agreement).
