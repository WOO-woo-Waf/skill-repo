# Project Engineering Standards

Codex skill for repo-grounded engineering hygiene: Git ignore rules, project layout, docs conventions, env handling, runtime artifacts, model-call boundaries, and verification.

## Key Rules

- Keep local runtime outputs, secrets, caches, logs, browser profiles, and large generated files out of Git.
- Put cloned third-party repositories under `.repo/`, `reference/`, `references/`, or `compare_projects/`.
- Do not commit another project's full working tree or `.git/` directory into the current repository.
- When external source code is needed as context, keep a small README or manifest with the URL, commit/tag, license note, reason, and reproduction command.
- Use `reference.gitignore` as a starting point when creating or auditing a project `.gitignore`.

## Files

- `SKILL.md`: main skill instructions.
- `reference.gitignore`: reusable ignore template for projects.
- `agents/openai.yaml`: skill UI metadata.
