# 09 — Coverage 70% gate

## Goal

Reach and enforce 70% overall coverage with JaCoCo, in the build and in CI. Tests only; no new production logic.

## Prerequisites

- 01 — JaCoCo report configured.
- 02–08 — the behavior being covered.

## Files you create in this issue

No new production files. Update `pom.xml` (JaCoCo check) and `.github/workflows/ci.yml` if needed; add test files only for real gaps.

## What to build

- Run `./mvnw verify` and read the JaCoCo report. List uncovered lines in business rules and endpoints: domain (02), application services (03–07), controllers (03, 06, 07). Add tests for uncovered branches following the TDD scope. Do not write dedicated tests for configuration, DTOs, or mappers to inflate the number; exclusions, if any, are explicit in the pom with a comment stating why.
- Bind the JaCoCo `check` goal to `verify` with a 70% overall line-coverage minimum. CI already runs `verify` from issue 01; confirm the gate actually executes there by inspecting the CI log, not by assuming.
- Prove the gate: temporarily raise the minimum above current coverage, run `./mvnw verify`, confirm the build fails, then restore 70% and confirm it passes. Record both runs in the pull request or commit message.

## Constraints

- Do not lower the target, exclude business code, or add assertion-free tests to pass.
- A bug found while adding coverage tests is fixed in the issue that owns the code, with the regression test kept.

## Acceptance checks

- [ ] `./mvnw verify` passes at 70% or above; the report is readable and the gate is bound to the lifecycle.
- [ ] The raise-and-fail proof was performed and documented.
- [ ] CI log shows the JaCoCo check executing and passing.
- [ ] All tests from 01–08 still pass.
