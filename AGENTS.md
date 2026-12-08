# Repository Guidelines

## Project Structure

ViveFloralAI currently contains contributor tooling. Each skill lives at `.agents/skills/<skill-name>/SKILL.md` with any supporting files beside it. The root `skills-lock.json` records the upstream source, commit, skill path, and computed hash for managed skills. Application source, tests, and assets have yet to be added.

## Development and Validation

The workspace has no configured build, local server, or automated test suite. Run these checks from `D:/ViveFloralAI` when editing the contributor tooling.

- `Get-ChildItem .agents/skills -Recurse -Filter SKILL.md` lists available skill definitions.
- `Get-Content skills-lock.json -Raw | ConvertFrom-Json | Out-Null` checks that the lockfile parses as JSON.
- For a changed skill, follow its instructions against a representative task and check that any referenced local files exist.

## Style and Naming

Use lowercase, hyphen-separated skill directory names such as `writing-for-agents`. Keep the entry file named `SKILL.md` and follow the existing YAML front matter and Markdown structure. Describe when to invoke each skill and give each procedure a clear completion condition. Match the lockfile's existing two-space indentation and preserve provenance when updating managed entries.

## Commits and Pull Requests

Git currently resolves to the parent drive root `D:/` and has no commit history. Verify the intended repository root with `git rev-parse --show-toplevel` before staging changes. For pull requests, summarize the change and the validation performed, and link any related issue.

## Documentation Lookups

Use Context7 for questions that depend on library, framework, SDK, API, CLI, or cloud service documentation. Resolve the library ID first unless an exact ID is supplied, then query one concept at a time using the relevant version when available.
