# HACS Default Readiness: CI and Coverage Design

## Intent

Prepare the Sainsbury's Home Assistant integration repository for HACS Default
submission by bringing its automated quality checks and release maintenance in
line with the useful practices in `pantherale0/ha-openfoodfacts`. The requested
scope is CI/workflows and test coverage; runtime integration behavior is out of
scope.

## Goals

- Retain and strengthen checks already run for tests, coverage, Ruff, Hassfest,
  and HACS validation.
- Identify missing repository automation by comparing the reference project's
  workflows and project metadata with this repository.
- Add only automation appropriate to this project, avoiding duplicate checks.
- Ensure workflow triggers, Python/runtime assumptions, dependency updates, and
  release processes are coherent and maintainable.

## Non-goals and anti-goals

- No changes to integration features or runtime behavior.
- No lowering of the existing 95% test coverage threshold without evidence and
  explicit approval.
- Do not copy workflows mechanically or introduce redundant CI jobs.
- Do not submit the repository to HACS Default or perform external GitHub
  actions as part of this work.

## Current state and constraints

- `.github/workflows/test.yml` runs pytest on Python 3.14 and gates coverage at
  95%; it currently installs `pysainsburys==1.0.3` while the integration
  manifest declares `1.0.4`, which should be reconciled if confirmed accidental.
- `.github/workflows/lint.yml` runs Ruff lint and format checks.
- `.github/workflows/validate.yml` runs Hassfest and HACS validation; HACS
  validation currently ignores `brands`. Existing SVGs are under a nonstandard
  plural `brands/` folder, while HACS Default checks for `brand/icon.png`.
- Pytest configuration enables branch coverage. There are tests for auth,
  config flow, entities, setup, LLM, and services.
- Dependency automation currently includes Dependabot and Renovate
  configuration; inspect for overlap before adding or modifying automation.
- Keep existing action pinning and least-privilege workflow permissions.

## Approaches considered

1. **Targeted readiness comparison (selected):** compare current CI and
   repository automation with the reference project, validate current HACS
   readiness needs, and add/fix only gaps that provide distinct value. This
   preserves existing quality gates and avoids unnecessary workflow churn.
2. **Mirror the reference wholesale:** copy its CI/release/dependency workflow
   structure. This is easier to compare superficially but risks duplicated or
   unsuitable automation and was not selected.

## Proposed implementation

Audit current workflow and dependency automation against the reference and
current HACS Default expectations. Correct identified inconsistencies, add
missing CI/release/coverage automation only where useful, and retain the
existing quality gates. Update documentation or configuration only where
required for those workflows. Confirm the test dependency version and the
brands validation exception before changing either.

## Verification

Run the relevant local tests, coverage command, Ruff checks, and available
Hassfest/HACS validation. Review workflow YAML and trigger/permissions behavior.
Report checks that require GitHub Actions or external credentials and cannot be
verified locally.

## Builder decisions

The implementer may choose the specific CI actions and release/dependency
automation based on current project conventions and verified reference
workflows. Keep actions pinned consistently with existing workflows.
