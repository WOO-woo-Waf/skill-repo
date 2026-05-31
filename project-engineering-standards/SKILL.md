---
name: project-engineering-standards
description: Apply repo-grounded engineering standards for project initialization, cleanup, and structure decisions. Use when Codex needs to set up or audit a project for Git initialization, .gitignore/.gitattributes/.editorconfig, runtime artifacts, docs organization, .env/.env.example handling, model/LLM configuration, core library boundaries, scripts, tests, or repository file layout.
---

# Project Engineering Standards

## Core Workflow

Use this skill to make a project easier to maintain without forcing a generic template onto it.

1. Read project instructions first: `AGENTS.md`, `README.md`, `pyproject.toml` / package manifests, existing docs, and current `.gitignore`.
2. State the task goal, current structure, impact scope, risks, assumptions, and verification plan before making broad structural changes.
3. Preserve existing working patterns unless they conflict with the requested goal, security, reproducibility, or version-control hygiene.
4. Make the smallest useful change. Avoid renaming, moving, or abstracting unrelated files.
5. Keep secrets and high-churn runtime outputs out of Git. Keep stable, reviewable configuration in Git when it is part of product behavior.
6. After edits, verify with targeted commands and report any skipped checks.

## Repository Baseline

For Python or service-heavy projects, prefer this layout unless the repo already has a stronger convention:

```text
project-root/
  .editorconfig
  .env.example
  .gitattributes
  .gitignore
  AGENTS.md
  README.md
  pyproject.toml
  requirements-runtime.txt
  requirements-dev.txt
  src_or_package/
  tests/
  scripts/
  docs/
  runtime/
  artifacts/
  logs/
  .repo/
  reference/
  references/
```

Use these responsibilities:

- `src_or_package/`: importable core library and stable public APIs.
- `tests/`: automated tests matching the package structure; keep deprecated or slow suites explicitly marked or excluded.
- `scripts/`: repeatable developer or operations entrypoints; scripts should call library code rather than duplicate core logic.
- `docs/`: design, requirements, guides, runbooks, and project decisions.
- `runtime/`: local runtime state and canonical runtime config. Commit only stable config subtrees that need review, such as `runtime/site_configs/**`; ignore volatile children by default.
- `artifacts/`: generated run outputs, probes, screenshots, smoke reports, temporary HTML/JSON, and test basetemp output. Ignore by default.
- `logs/`: local logs. Ignore by default.
- `.repo/`, `reference/`, `references/`, or `compare_projects/`: upstream clones, comparison projects, downloaded SDKs, vendor examples, or large external references. Ignore contents unless a small manifest, README, or patch file is intentionally maintained.
- `standalone_services/`: independently deployable helper services with their own README, requirements, and compose/Docker files.

Keep repo root quiet. Move one-off probes into `scripts/`, `tests/`, `docs/`, or `artifacts/` depending on whether they are reusable code, verification, documentation, or output.

## Git Standards

When initializing or cleaning Git:

1. Add `.gitignore`, `.gitattributes`, and `.editorconfig` before the first meaningful commit.
2. Review `git status --short` before and after edits.
3. Do not commit `.env`, secrets, browser profiles, local databases, caches, logs, generated HTML, screenshots, or large archives.
4. Do not hide source-like product config just because it lives under `runtime/`; add explicit unignore rules for stable runtime config that must be reviewed.
5. Prefer ignoring directories by responsibility rather than by accident-prone filename patterns alone.
6. Keep generated C/Cython/binary build artifacts ignored unless they are intentionally vendored.
7. Put cloned third-party repositories under `.repo/`, `reference/`, `references/`, or `compare_projects/`, and ignore those directories by default. Do not commit another project's `.git/` directory or full working tree into the current repo.
8. If external code is needed for review context, commit a small manifest instead of the clone: source URL, commit/tag, why it is referenced, local path, license note, and reproduction command.
9. If a third-party project must be vendored, document the reason, license, version, update process, and expected owner approval. Treat this as an explicit exception, not the default for references.

Use `reference.gitignore` from this skill as a starting point when creating or auditing a repository `.gitignore`; merge it with the project's existing ignore rules instead of replacing project-specific rules blindly.

Recommended ignore groups:

```gitignore
# Python/build/test
__pycache__/
*.py[cod]
build/
dist/
*.egg-info/
.pytest_cache/
.mypy_cache/
.coverage*
htmlcov/

# Environments and secrets
.env
.env.local
.env.*.local
.venv/
venv/
.secrets/
secrets.json
credentials.json
api_keys.json
*.pem
*.key

# Runtime and generated outputs
artifacts/
logs/
runtime/*
!runtime/README.md
!runtime/site_configs/
!runtime/site_configs/**

# External clones and reference projects
.repo/
reference/*
references/*
compare_projects/*
!reference/README.md
!references/README.md
!compare_projects/README.md
!reference/*.md
!references/*.md
!compare_projects/*.md
!reference/*.patch
!references/*.patch
!compare_projects/*.patch

# Browser automation
chrome_cdp_profile*/
login_profiles/
user-data-dir/
.playwright/
.puppeteer/

# Local data and large files
data/
downloads/
cache/
*.db
*.sqlite3
*.zip
*.tar.gz
```

If a repo uses GitHub Actions or PR workflows, keep `.github/` tracked. Only ignore it when the project explicitly treats it as local scratch.

## Runtime Artifacts

Separate three kinds of files:

- Canonical config: stable, reviewable files that affect behavior, such as `runtime/site_configs/*.task_flow.json` or `runtime/search_configs/*.search.json`. Track these if they are part of the product.
- Execution records: traces, snapshots, probe results, token usage, screenshots, browser profiles, and temporary extraction outputs. Put these under `artifacts/`, `runtime/execution_*`, or a timestamped runtime child and ignore them.
- Local state: login sessions, QR images, cookies, database files, and credentials. Keep ignored and document how to regenerate.

Use timestamped output folders for experiments:

```text
artifacts/<task-name>/YYYYMMDD_HHMMSS/
runtime/<feature>_runs/YYYYMMDD-HHMMSS-<site-or-case>/
```

When an artifact supports a design conclusion, link to it from docs but do not commit it unless it is small, stable, and required for regression fixtures.

## Docs Standards

Docs must connect requirements, code reality, implementation plan, and verification.

For `docs/design-architecture/`, organize by the current topic or task, not by a fixed functional bucket. The core rule is: one sustained topic or task gets one directory, and that directory contains its plans, analysis, guides, status docs, and summaries.

Use this structure:

```text
docs/
  design-architecture/
    README.md
    DOCUMENTATION_STANDARD_YYYY-MM-DD.md
    <topic-kebab-case>/
      <PROJECT>_<TOPIC>_<TYPE>_YYYY-MM-DD.md
  site_tests/
  sow/
  mcp/
```

Topic directory rules:

- Use English `kebab-case`, such as `homepage-entry-discovery`, `async-browser-runtime`, `runtime-operator-refactor`, or `parser-mineru`.
- Make the directory name describe the actual topic or task, not a vague capability word.
- Create a new topic directory when the work is a new sustained effort and existing directories do not fit.
- Update the topic index, usually `docs/design-architecture/README.md`, when adding a new topic directory.
- Do not dump new docs into the docs root.
- Do not force a new topic into an unrelated old directory because it is convenient.
- Do not mix unrelated long-running tasks in one broad directory.

Formal document filenames must include the version date at the end:

```text
<PROJECT>_<TOPIC>_<TYPE>_YYYY-MM-DD.md
```

Use uppercase document type tokens inside the topic directory, such as `PLAN`, `DESIGN`, `GUIDE`, `ANALYSIS`, `SUMMARY`, `CHECKLIST`, or `STATUS`. The document type is part of the filename, not a root-level directory category.

Date rules:

- Use `YYYY-MM-DD`.
- Treat the date as the date this document version was formed, not a casual last-modified timestamp.
- For small revisions, keep the original filename and add an update note inside the document.
- For major phase changes, create a new dated document instead of overwriting the old version boundary.
- Do not invent dates for old historical files, but require new documents to follow the date convention.

For formal design or plan docs, include:

- Background
- Goal
- Non-goals
- Requirements analysis
- Current code analysis with file/module references
- Recommended design and alternatives
- Detailed change list
- Necessary refactor note, if any
- Impact scope
- Risks and constraints
- Verification plan
- Open questions

For guides or runbooks, include:

- Usage scenario
- Prerequisites
- Operation steps
- Parameter descriptions
- Failure handling or rollback
- Validation steps

For summaries or retrospectives, include:

- Change background
- Completed work
- Incomplete work
- Deviations from the original plan
- Residual risks or known issues
- Next actions

Use `midterm-archive/` only for intermediate drafts, investigation notes, or historical material that should be preserved but is no longer the formal current plan. Do not place formal plans, implementation guides, or final summaries there.

## Env Standards

Use `.env.example` as the contract and `.env` as local private state.

1. Keep `.env` ignored.
2. Add every supported env var to `.env.example` with a commented example, purpose, and safe placeholder.
3. Use prefixes by subsystem:
   - `LLM_*`: generic text model config.
   - `VLM_*`: vision or multimodal model config.
   - `PARSER_LLM_*`: parser-specific model override.
   - `COD_LLM_*`: crawler/planner-specific model override.
   - `<APP>_*`: business service config, storage, database, runtime roots, and feature flags.
4. Let specialized env fall back to generic env when appropriate, for example `COD_LLM_* -> PARSER_LLM_* -> LLM_*`.
5. Validate required env at command/service startup, not at import time. Imports should remain usable in tests and tooling.
6. Provide an env snapshot helper that reports `<set>` / `<missing>` without printing secret values.
7. Feature flags should have conservative defaults and explicit names, such as `AJ_CRAWL_USE_LLM_PLANNER=false`.

Do not put real API keys, tokens, database URLs, cookies, or browser sessions in docs, examples, tests, or committed JSON.

## Model Call Standards

Centralize LLM/VLM calls behind a small library boundary. Do not instantiate provider clients throughout business code.

Preferred pattern:

- `config` module reads env and exposes typed/defaulted settings.
- `LLMConfig` or equivalent carries temperature, max tokens, model family, timeout, provider override, and purpose.
- `unified_llm` / `unified_llm_async` or equivalent creates OpenAI-compatible clients and records usage.
- Domain agents receive config or use subsystem defaults; they should not read unrelated env directly.
- Parser, planner, router, extractor, and vision paths can use separate env prefixes while sharing the same unified client layer.

Engineering rules:

1. Default to deterministic settings for planning and parsing, usually `temperature=0`.
2. Pass `timeout_s`, `max_tokens`, and `context_window_tokens` explicitly for long-context or reasoning models.
3. Trim or budget large HTML/DOM inputs before the provider call, and keep a final context-window guard in the unified layer.
4. Store token usage and model diagnostics under ignored runtime/artifact paths.
5. When adding a model path, add fake-client or monkeypatch tests so CI does not require real credentials.
6. Skip live integration tests when required env is missing; do not fail local test collection because an API key is absent.

## Core Library Boundaries

Keep a clear boundary between reusable library code, service adapters, and project-specific operations:

- Core package: models, runtime abstractions, parsing, execution, storage interfaces, and public entrypoints.
- Business runner or app module: input plans, repository adapters, object storage, CLI orchestration, and product-specific mapping.
- Infrastructure adapters: browser runtime, HTTP clients, external services, databases, and storage backends.
- Deprecated code: isolate under `deprecated/` and exclude from default tests unless intentionally validating compatibility.
- Standalone services: keep deployable services self-contained; avoid importing application internals unless that dependency is deliberate.

Scripts and CLIs should be thin. If a script grows reusable logic, move that logic into the core package and leave the script as an entrypoint.

## Testing And Verification

Choose checks based on change scope:

- Structure or ignore change: run `git status --short` and confirm intended files are tracked/ignored.
- Env/config change: test missing-env, alias/fallback, default, and secret-redaction paths.
- Runtime artifact change: run a small command and confirm outputs land under ignored directories.
- Docs change: verify file path, topic directory, date suffix, and links to code/artifacts.
- Model-call change: run unit tests with fake clients plus one optional live smoke command when credentials are available.
- Core library change: run targeted unit tests first, then broader package tests if public contracts moved.

For Python projects with pytest, prefer a repo-configured basetemp under `artifacts/test_tmp` so test scratch output stays ignored and predictable.

## Output Expectations

When using this skill, report:

- What was standardized.
- What was intentionally left unchanged.
- Which files were changed.
- Which checks were run.
- Any assumptions or follow-up decisions the project owner should confirm.
