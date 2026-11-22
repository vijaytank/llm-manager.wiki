# Fun facts

A few light notes about the LLM Manager codebase.

## Project origins

LLM Manager is built on top of [llama.cpp](https://github.com/ggerganov/llama.cpp), Georgi Gerganov's C/C++ library for LLM inference. The name "LLM Manager" reflects its role: it manages the full local inference lifecycle — hardware profiling, parameter derivation, model serving, and client routing — rather than being a model itself.

## Repo age

Git history shows the first commit on **11 July 2026** ("initial commit: add basic files and architecture documentation"), with active development through **November 2026**. The codebase is roughly four to five months old at the time of this writing.

## Longest file

`main.ps1` is the largest single script at roughly 850 lines. It hosts the interactive setup wizard that collects model paths, cloud fallback settings, and integrations, then writes `llo-config.json` and invokes `SetupRouter.ps1`. It's the natural entry point for anyone changing the onboarding flow.

## No bot commits

The project has a single contributor (Vijay Tank) and no bot-attributed commits on `develop` — no Dependabot, no GitHub Actions, no Copilot co-authorship show up in git history. So 100% of commits are human-attributed, though inline AI tool use leaves no trace in git.

## Dependency archaeology

The Tauri desktop app pins the Tauri 2.x ecosystem, updated in a late-July 2026 commit (`deps: update Tauri ecosystem to latest 2.x versions`). The Python context manager pins pytest and httpx for its 11 test modules. llama.cpp itself is an external dependency, not vendored in the repo — the manager downloads templates and grammars from upstream at setup time.

## Related pages

- [Overview](overview) — what LLM Manager does
- [Architecture](overview--architecture) — hardware classification and decision flow
- [Lore](lore) — full timeline and history
- [Getting started](overview--getting-started) — install and run
