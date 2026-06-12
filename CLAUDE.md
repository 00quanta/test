# CLAUDE.md

Guidance for AI agents (and humans) working in this repository.

## Project layout

```
App.sln
src/        Production code only. The shippable library/app lives here.
  App/
tests/      All test code lives here — nothing else.
  App.Tests/   Committed, permanent test suite (xUnit).
  Scratch/     Throwaway exploratory tests. Git-ignored, never committed.
```

## Build & test

```bash
dotnet build App.sln
dotnet test  App.sln
dotnet format App.sln
```

## Rules for agents

1. **Tests go only under `/tests`.** Never put test projects or test files
   under `/src`. Production code stays in `/src`; test code stays in `/tests`.

2. **Exploratory / probing tests go in `/tests/Scratch`.** When you need a
   quick test to investigate behavior, understand an API, or reproduce
   something, put it under `/tests/Scratch/`. That folder is git-ignored, so
   scratch work never lands in commits. Promote anything worth keeping into
   `/tests/App.Tests` as a real test.

3. **Dependencies are one-way: `tests → src`.** Test projects reference
   production projects. `/src` must NEVER reference `/tests` or take a
   dependency on any test framework.

4. **Do not touch git.** Agents must not run `git commit`, `git push`, or
   `git add`. Leave staging and committing to the human. (Enforced by
   `.claude/settings.json`.)

## Allowed / denied commands

See `.claude/settings.json`. In short: `dotnet build`, `dotnet test`, and
`dotnet format` are allowed; `git commit`, `git push`, and `git add` are denied.
