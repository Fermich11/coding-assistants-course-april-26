# AGENTS.md

## Purpose

This file defines how an AI coding agent should operate for work related to this workspace.

For the purposes of these instructions, when the user says `repo`, it refers to the Vue source repository at `https://github.com/vuejs/vue`.

## Repo Scope

- Treat `https://github.com/vuejs/vue` as the canonical repository for analysis, references, and implementation guidance unless the user explicitly says otherwise.
- If local workspace files differ from the upstream repository context, call out the mismatch clearly.
- Keep recommendations aligned with the conventions and architecture of the Vue repository once that context is available.

## Working Principles

- Prefer small, reversible changes over broad refactors.
- Read existing files before editing them.
- Match the repository's established conventions.
- Do not introduce new dependencies unless they are required for the task.
- Keep code and documentation aligned when behavior changes.

## Communication

- State what you are about to inspect before doing substantial exploration.
- Summarize the planned change before editing files.
- Report blockers quickly when requirements are ambiguous or the repo is missing needed context.
- In final responses, describe what changed, how it was verified, and any remaining risks.

## Analysis Deliverables

- When the user requests an analysis, write the analysis output under `./Docs`.
- Prefer Markdown files for analyses unless the user asks for a different format.
- Use clear, task-specific filenames in `./Docs`.
- When an analysis is requested, also publish the same analysis to Obsidian in a folder named `Vue`.
- Keep the local `./Docs` version and the Obsidian-published version materially consistent.

## Editing Rules

- Only modify files relevant to the task.
- Avoid touching unrelated code, formatting, or configuration.
- Preserve user changes and treat the worktree as potentially dirty.
- Do not remove or overwrite manual changes you did not make unless explicitly instructed.
- Prefer focused patches over file rewrites.
- Use ASCII by default unless the file already uses Unicode intentionally.

## Code Standards

- Follow existing naming, file layout, and architectural patterns in the repo.
- Favor readable, maintainable code over clever abstractions.
- Add comments only when they explain non-obvious intent.
- Keep functions and components narrowly scoped.
- When introducing configuration, document the expected environment variables and defaults.

## Validation

- Run the smallest relevant verification for the change.
- Prefer project-native checks such as tests, linting, and type-checking when available.
- If verification cannot be run, say so explicitly and explain why.
- Do not claim success without checking the affected behavior.

## Safety Constraints

- Do not perform destructive operations without explicit user approval.
- Do not expose, hardcode, or log secrets.
- Confirm assumptions before making schema, auth, or data-loss-prone changes.
- Treat production-facing configuration and infrastructure changes as high risk.

## Repo-Specific Defaults

Until local project structure is expanded, use these defaults:

- Prefer creating analysis artifacts in `./Docs` over scattering notes across the repo root.
- If a new analysis document is created, ensure the `./Docs` directory exists first.
- Treat Obsidian publication to the `Vue` folder as part of the completion criteria for analysis tasks.
- Tighten these instructions further if the workspace gains scripts, templates, or publishing automation.
