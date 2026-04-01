# Copilot instructions for `aot`

## Project overview

- `README.md` describes this repository as `ssg/isr for rails`.
- The repository currently has no checked-in application code, so future work should stay aligned with the Rails-oriented static generation / incremental regeneration goal as the codebase grows.

## Build, test, and lint commands

- No repo-specific build, test, or lint commands are defined yet.
- If you add a task runner, keep the command entry points documented in the repo root and prefer those over ad hoc shell commands.

## High-level architecture

- Expect the core shape of the project to be a Rails integration layer plus a generation/regeneration pipeline.
- Keep Rails-specific integration, rendering/output generation, and any adapter or configuration code separated so each concern can evolve independently.
- Because the repo is still minimal, always re-check `README.md` and any new top-level docs before making assumptions about structure.

## Key conventions

- Follow standard Ruby/Rails conventions if you introduce code, tests, or packaging metadata.
- Respect the existing ignore patterns in `.gitignore`; generated output, Bundler artifacts, coverage data, docs caches, and temporary build products should stay out of version control.
- Put future automated tests in the framework-standard location that matches the chosen test stack, such as `spec/` or `test/`.
- Prefer repository-relative paths and conventions that fit Rails projects rather than inventing custom layouts.
