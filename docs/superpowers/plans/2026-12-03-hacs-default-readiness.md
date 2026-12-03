# HACS Default Readiness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fill meaningful CI, coverage-reporting, and release-automation gaps in preparation for HACS Default submission without changing integration runtime behavior.

**Architecture:** Preserve the current independent lint, test, and validation workflows, improving triggers, dependency consistency, and test artifacts. Add release-please automation using the existing integration manifest version and package a version-verified HACS integration ZIP on published releases.

**Tech Stack:** GitHub Actions, Python 3.14, pytest-cov, Ruff, Hassfest, HACS action, Google Release Please.

**Spec:** `docs/superpowers/specs/2026-12-03-hacs-default-readiness-design.md`

## Global Constraints

- No changes to integration features or runtime behavior.
- Do not lower the existing 95% test coverage threshold.
- Do not copy workflows mechanically or introduce redundant CI jobs.
- Do not submit the repository to HACS Default or perform external GitHub actions.
- Keep action pinning consistent with the current repository and use least-privilege permissions.
- Preserve successful tests, coverage, Ruff, Hassfest, and HACS checks.

## Review Focus

- Pull requests from forks must run read-only CI without requiring secrets; ensure coverage upload handles missing OIDC/config gracefully or is restricted appropriately.
- Release tag and manifest version disagreement must fail packaging rather than publish an incorrectly versioned ZIP.
- Branch coverage must continue enforcing at least 95%, including when coverage artifacts are generated.
- Release automation must not publish from non-main branches or create a release PR on every ordinary push.
- HACS brand validation must not be silently skipped when brand assets are already present.

---

### Task 1: Align CI checks and HACS validation

**Files:**
- Modify: `.github/workflows/test.yml`
- Modify: `.github/workflows/lint.yml`
- Modify: `.github/workflows/validate.yml`

**Interfaces:**
- Consumes: `requirements_common.txt`, `requirements_dev.txt`, existing 95% coverage configuration.
- Produces: CI triggered for all pull requests and main pushes, with read-only permissions and test dependency compatibility checked; HACS validation without the existing brands exception.

- [ ] **Step 1: Update test workflow triggers and dependency install**

  Configure `pull_request` without branch filtering, preserve push to `main` and manual dispatch, add top-level `contents: read`, install test dependencies from `requirements_dev.txt`, and remove the explicit `pysainsburys==1.0.3` install so tests use the 1.0.4 version already pinned in `requirements_common.txt`.

- [ ] **Step 2: Add dependency compatibility check**

  Run `python3 -m pip check` after installation and before pytest.

- [ ] **Step 3: Update lint and validation pull request triggers**

  Ensure both workflows run on pull requests from any branch while retaining existing push/manual/schedule triggers where present. Keep workflow permissions empty unless a job needs access.

- [ ] **Step 4: Enable HACS brands validation**

  Add `custom_components/sainsburys/brand/icon.png` (and `logo.png`) using the existing SVG assets as source, then remove the `ignore: brands` input from `.github/workflows/validate.yml`.

- [ ] **Step 5: Validate workflow changes**

  Run available YAML/workflow validation and the existing local test and lint commands. Confirm the CI test install resolves `pysainsburys==1.0.4` and retains `--cov-fail-under=95`.

### Task 2: Publish coverage reports as CI artifacts

**Files:**
- Modify: `.github/workflows/test.yml`
- Modify: `.gitignore` only if artifact output requires a new ignored local file

**Interfaces:**
- Consumes: pytest-cov configured in the existing development requirements.
- Produces: terminal missing-lines report plus `coverage.json` and `coverage.xml`, uploadable as a workflow artifact after test execution.

- [ ] **Step 1: Extend pytest coverage outputs**

  Keep `--cov-fail-under=95` and `--cov-report=term-missing`; add JSON (`coverage.json`) and XML (`coverage.xml`) coverage reports.

- [ ] **Step 2: Upload coverage artifact**

  Add `actions/upload-artifact` to retain JSON and XML reports, using `if: always()` and `if-no-files-found: ignore` so reports are attached even on test failure when produced.

- [ ] **Step 3: Verify local coverage outputs**

  Run `pytest --cov=custom_components.sainsburys --cov-report=term-missing --cov-report=json:coverage.json --cov-report=xml:coverage.xml --cov-fail-under=95` and verify both files are generated and the threshold remains enforced.

### Task 3: Add automated release management and HACS ZIP packaging

**Files:**
- Create: `.github/workflows/release.yml`
- Create: `release-please-config.json`
- Create: `.release-please-manifest.json`

**Interfaces:**
- Consumes: `custom_components/sainsburys/manifest.json` version `0.1.0`, repository default branch `main`, and GitHub Actions release permissions.
- Produces: release-please release PRs and GitHub releases; a `sainsburys.zip` asset containing only `custom_components/sainsburys/`, with embedded manifest version matching the release tag.

- [ ] **Step 1: Configure release-please package metadata**

  Configure package `.` as release type `simple`, tags with `v` prefix and no component suffix, and update `custom_components/sainsburys/manifest.json` `$.version` as an extra file. Initialize `.release-please-manifest.json` at `0.1.0`, matching the current integration manifest; note the repository currently has no tags.

- [ ] **Step 2: Add release workflow**

  On pushes to `main`, run release-please with `contents: write`, `issues: write`, and `pull-requests: write` permissions and serialized concurrency. When a release is created, check out its tag and package `custom_components/sainsburys` as `sainsburys.zip`.

- [ ] **Step 3: Verify the release package version**

  Before upload, validate ZIP integrity and parse archived `manifest.json`; fail unless its version equals the tag after removing the leading `v`.

- [ ] **Step 4: Upload release asset**

  Upload the ZIP to the created GitHub release using `gh release upload` and the workflow token. Do not add manual tag repair inputs unless required by the repository's established release process.

- [ ] **Step 5: Verify release configuration locally**

  Parse both JSON config files, validate workflow YAML, and use a local packaging check (or equivalent script) to prove the archive contains the integration files and rejects a tag/manifest version mismatch. Document that GitHub token permissions and actual release publication are verified only in Actions.

### Task 4: Run full readiness verification

**Files:**
- Verify: `.github/workflows/*.yml`
- Verify: `custom_components/sainsburys/manifest.json`

**Interfaces:**
- Consumes: outputs from Tasks 1–3.
- Produces: locally verified tests, coverage threshold, lint/format, configuration syntax, HACS/Hassfest validation where available.

- [ ] **Step 1: Run tests and coverage**

  Run `pytest --cov=custom_components.sainsburys --cov-report=term-missing --cov-report=json:coverage.json --cov-report=xml:coverage.xml --cov-fail-under=95`.

- [ ] **Step 2: Run lint and formatting checks**

  Run `scripts/lint`.

- [ ] **Step 3: Run integration validations**

  Run available Hassfest and HACS validation commands; report any checks requiring GitHub Actions or external credentials instead of claiming they passed locally.

- [ ] **Step 4: Inspect final diff**

  Confirm only CI/workflow/release configuration, required brand assets, and necessary documentation/configuration are changed; no runtime integration behavior changed.
