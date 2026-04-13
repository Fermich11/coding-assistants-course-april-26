---
name: repo-onboarding-publisher
description: Analyze a source repository, defaulting to the Vue 2 repository at https://github.com/vuejs/vue when the user says "the repo" or gives no local path, then produce a Markdown onboarding document with overview, structure, key modules, one beginner-friendly component example plus its related test coverage, a step-by-step explanation, and a Mermaid diagram, and publish the final document to Obsidian via MCP.
---

# Repo Onboarding Publisher

## Overview

Use this skill to turn a repository into a concise onboarding note for new readers and contributors. The workflow produces a local Markdown file under `./Docs/` and then publishes the same content to Obsidian through MCP.

Default repository context: `https://github.com/vuejs/vue`

If the user says "the repo" or does not provide a path, treat the target repository as `https://github.com/vuejs/vue`.

## Workflow

### 1. Resolve the target repository

Choose the repository source in this order:

- use the user-provided local path if one is explicitly given
- otherwise, if the user says "the repo", use `https://github.com/vuejs/vue`
- otherwise default to `https://github.com/vuejs/vue`

When working from the GitHub repository context, prefer a local checkout if one is available. If there is no local checkout, analyze the repository through the available primary-source tools instead of relying on memory.

### 2. Build context from primary sources

Inspect the repository before writing:

- root docs such as `README.md`, `CONTRIBUTING.md`, `package.json`, workspace files, and changelog files
- CI and tooling files such as `.github/workflows/`, linting config, test config, and build scripts
- top-level directories and a representative sample of files inside them
- one candidate beginner component example and its nearby tests or usage examples

Prefer repository-owned sources over assumptions. If onboarding or architecture notes already exist, treat them as supporting context, not as the only source of truth.

### 3. Summarize the repository structure

Describe the repo at the right level for a newcomer:

- what the repository is for
- how it is organized at the top level
- whether it behaves like a framework runtime, a monorepo, a package set, or a mixed codebase
- which folders are the best places to start
- which files define tooling, testing, and contribution rules

Keep the structure summary practical. A newcomer should be able to decide what to open next from this section alone.

### 4. Pick one beginner-friendly example for a component and testing

Choose a small example that includes both implementation and verification:

- one beginner-friendly component or component-focused feature file
- one related test file or spec that shows expected behavior

Selection criteria:

- small and readable in one sitting
- low dependency surface
- representative of repository conventions
- enough behavior to teach how the repo structures implementation and tests together

If multiple options are plausible, pick one pair and briefly justify the choice in the onboarding note.

### 5. Explain the example step by step

Walk through the chosen component and test pair in a way a first-time contributor can follow:

1. State what the component or feature is responsible for.
2. Describe the main functions, classes, or exports in reading order.
3. Explain important branching, validation, or rendering logic.
4. Show how the related test or spec verifies the behavior.
5. Explain how to run, inspect, or verify the example safely.
6. Connect the pair back to broader repo conventions.

Keep the explanation concrete. Reference real files, functions, and commands found in the repository.

### 6. Generate one Mermaid diagram

Include exactly one Mermaid diagram in the onboarding document.

Requirements:

- use a fenced `mermaid` block
- prefer `flowchart TD`
- show the repo root, key documentation and tooling files, major folder groups, and the selected component and test example
- keep labels short so the diagram renders cleanly in Markdown and Obsidian

### 7. Write the onboarding document in Markdown

Always produce a Markdown onboarding document and save it locally under `./Docs/` before publishing it.

Default filename:

- `./Docs/<repo-basename>-onboarding.md`

If a more specific filename is clearly better, use it. Keep the note concise, factual, and directly useful for onboarding. Follow the structure in [references/onboarding-template.md](references/onboarding-template.md).

The document must include these sections, using these headings unless the user asks otherwise:

- `## Overview`
- `## Structure`
- `## Key Modules`
- `## Beginner Starting Point`
- `## Example Explanation`
- `## Learning Path`

The Mermaid diagram belongs in the `Structure` section.

### 8. Publish to Obsidian via MCP

After the local Markdown file is ready, publish the final document to Obsidian.

Default note path:

- `Vue/<repo-basename>-onboarding.md`

Publishing rules:

- first check for an existing note with the same path
- if the path already exists and the user did not ask to overwrite, publish to `Vue/<repo-basename>-onboarding-YYYY-MM-DD.md`
- use the Obsidian MCP tools to create the note with the full Markdown content
- tell the user both the local file path and the Obsidian note path

If Obsidian MCP is unavailable, still create the local Markdown file and clearly report that publishing was blocked.

## Vue Repository Guidance

When the target is `https://github.com/vuejs/vue`, bias the analysis toward these sources:

- `README.md`
- contribution guidance and issue templates under `.github/`
- `package.json`, `pnpm-workspace.yaml`, and test or build config files
- major top-level directories such as `src/`, `packages/`, `compiler-sfc/`, `examples/`, `test/`, `types/`, and `scripts/`

Focus the onboarding note on how the repository is organized for a contributor:

- framework source versus packaging and distribution
- where runtime and compiler code live
- where examples and tests live
- which files define package boundaries and tooling

For the beginner-friendly example, prefer a component-oriented implementation file paired with a directly related test. Good candidates are:

- a focused built-in component or component-adjacent module under `src/core/components/` or `src/platforms/web/runtime/components/`
- the nearest matching spec under `test/unit/` or another repository-owned test location

Avoid choosing a large entry-point file if a narrower component plus test pair teaches the same conventions with less cognitive load.

## Output Checklist

Before finishing, confirm the document includes all of these:

- repository purpose
- `Overview` section
- `Structure` section
- `Key Modules` section
- `Beginner Starting Point` section
- `Example Explanation` section
- `Learning Path` section
- one Mermaid diagram
- one component-oriented example and one related test example
- local Markdown file in `./Docs/`
- Obsidian publication attempt via MCP to the `Vue` folder

## Failure Handling

- If the repo path does not exist and no repository context is otherwise available, stop and report that clearly.
- If there are multiple plausible component-plus-test pairs, choose one and briefly justify it.
- If repository metadata conflicts, prefer operational sources such as package metadata, build config, or CI workflows over stale prose.
- If publishing fails, do not discard the local onboarding document.
