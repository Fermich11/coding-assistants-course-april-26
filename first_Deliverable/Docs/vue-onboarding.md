# Vue 2 Repository Onboarding

## Overview

This note is an onboarding guide for `https://github.com/vuejs/vue`, the Vue 2 source repository.

For a new contributor, the main point is to separate three concerns early:

- `src/` contains framework source code.
- `test/` contains the verification surface.
- top-level config files and scripts explain how the repo is built, packaged, and validated.

The repository is not a minimal single-package app. It is a framework codebase with runtime sources, packaging layers, compiler-related code, examples, and tests.

## Structure

The top-level layout is easiest to read in four groups:

- docs and policy files such as `README.md` and contribution guidance under `.github/`
- framework source under `src/`
- package and distribution-oriented areas such as `packages/`, `compiler-sfc/`, and `dist/`
- verification and examples under `test/` and `examples/`

```mermaid
flowchart TD
  R[vuejs/vue]
  R --> GH[.github]
  R --> README[README.md]
  R --> PKG[package.json]
  R --> WS[pnpm-workspace.yaml]
  R --> SRC[src]
  R --> PACK[packages]
  R --> SFC[compiler-sfc]
  R --> EX[examples]
  R --> TEST[test]
  R --> TYPES[types]
  SRC --> CORE[src/core]
  CORE --> COMP[src/core/components]
  COMP --> KA[keep-alive.ts]
  TEST --> UNIT[test/unit]
  UNIT --> FEAT[test/unit/features/component]
  FEAT --> KASPEC[component-keep-alive.spec.ts]
```

The practical reading order for a newcomer is:

1. `README.md` for project status and scope.
2. contribution guidance under `.github/`.
3. `src/` for runtime behavior.
4. `test/` to see how behavior is locked down.

## Key Modules

- `src/`: core framework implementation.
- `packages/`: separately distributed packages and packaging boundaries.
- `compiler-sfc/`: single-file component compiler support.
- `test/`: unit, integration, transition, and platform-specific verification.
- `scripts/`: build and repo automation.
- `types/`: published and compatibility-oriented type definitions.

Two repo-level ideas matter early:

- source code and packaging code are separated, so not every top-level directory changes for every feature
- tests are extensive and are part of understanding behavior, not just regression protection

## Beginner Starting Point

Start with this pair:

- component file: `src/core/components/keep-alive.ts`
- related test file: `test/unit/features/component/component-keep-alive.spec.ts`

This is a good first example because it is small enough to reason about locally, but it still shows real framework behavior:

- component-level logic
- cache management
- lifecycle-sensitive behavior
- focused unit coverage

It also avoids the overhead of starting from a large entry point.

## Example Explanation

Chosen component path: `src/core/components/keep-alive.ts`

Chosen test path: `test/unit/features/component/component-keep-alive.spec.ts`

Step by step:

1. `keep-alive.ts` is a built-in abstract component. Its job is to cache component instances instead of fully destroying and recreating them on every toggle.
2. The helper `_getComponentName` extracts the component name from vnode options. This matters because include and exclude filtering is name-based.
3. The `matches` helper centralizes pattern matching for include and exclude rules. That keeps the filtering logic readable instead of scattering string, array, and regex checks through the component.
4. `pruneCache` and `pruneCacheEntry` handle eviction. That is the key operational behavior of the component: caching is useful only if stale entries can be removed when rules change.
5. The paired spec file exists specifically for keep-alive behavior and includes an `assertHookCalls` helper. That is a strong signal that the test coverage focuses on lifecycle-sensitive outcomes rather than only DOM snapshots.
6. Reading the pair together shows an important Vue repo habit: behavior lives in focused runtime modules, and tests validate the contract in a nearby feature-specific spec instead of depending on one giant umbrella test.

How to inspect it safely:

- read the component file first from top to bottom
- then open the paired spec and map each assertion back to cache or lifecycle behavior
- only after that expand outward to other component specs in the same `test/unit/features/component/` folder

## Learning Path

Recommended path:

1. Read `README.md` to confirm you are in the Vue 2 repository and not the actively maintained Vue 3 repository.
2. Read contribution guidance under `.github/` for expectations and workflow.
3. Read `src/core/components/keep-alive.ts`.
4. Read `test/unit/features/component/component-keep-alive.spec.ts`.
5. Broaden out to nearby component specs, then to other folders under `src/core/`.

Safe first contribution ideas:

- improve wording or internal comments around a small component-focused area after confirming the repo style
- tighten or clarify a focused test once you understand the intended lifecycle behavior

## Sources

- GitHub repository page: https://github.com/vuejs/vue
- Contribution guide: https://github.com/vuejs/vue/blob/dev/.github/CONTRIBUTING.md
- Repository code index and file map: https://gitextract.com/vuejs/vue
