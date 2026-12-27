---
project_id: "bytex-fork"
name: "Bytex Open-Source Trading Engine (Fork)"
folder: "BROWSER/BROWSER-AUTO/archive/bytex"
category: "archived-hackathon-repo"
tags:
  - csharp
  - dotnet-10
  - trading-engine
  - bytex
status: "archived-submitted"
priority: "low"
tech_stack:
  - C# / .NET 10
  - xUnit
git_repo: true
git_remote: "https://github.com/devC-here/bytex.git"
related_or_duplicate_of: "Fork https://github.com/devC-here/bytex.git (main @ 9a6856b)"
entrypoints:
  - "Bytex.slnx"
ports: []
last_modified: "2026-12-27"
---

# `bytex` — C#/.NET 10 Open-Source Trading Engine

## Overview & Goal

Fork of the **Bytex** C#/.NET 10 open-source trading engine used for the DoraHacks hackathon (`5` PRs; see [`../../docs/bytex_submission_details.md`](../../docs/bytex_submission_details.md)). Git: `main` @ `9a6856b`. Compiled `bin/`/`obj/` outputs are intentionally skipped from indexing.

## Top-Level Layout

| Subfolder | Contents |
| :--- | :--- |
| `src/` | Exchange adapters (`Binance`, `Bitget`, `Bybit`, `Databento`, `Gate`, `Hyperliquid`, `Kraken`, `Kucoin`, `Okx`, `Tardis`), `Bytex.Core`, `Bytex.Data`, `Bytex.Backtest`, `Bytex.Indicators`, `Bytex.Documents`, `Bytex.Live`, persistence (`Postgres`, `Redis`, `S3`) |
| `tests/` | xUnit test projects matching `src/` (incl. `Bytex.Backtest.Tests`, `Bytex.Adapters.Tests`, `Bytex.Live.Tests`) |
| `api/` | 19 public API surface snapshot `.txt` files |
| `docs/`, `examples/`, `bench/`, `.github/` | Architecture/ADR docs, strategy examples, BenchmarkDotNet project, CI & hackathon issue templates |

## Core Root Files

| File | Size | Lines | Key Symbols / Summary |
| :--- | ---: | ---: | :--- |
| `.dockerignore` | 95 B | 11 | 11 lines |
| `.editorconfig` | 1.9 KB | 51 | 51 lines |
| `.git-blame-ignore-revs` | 42 B | 1 | 1 lines |
| `.gitattributes` | 236 B | 14 | 14 lines |
| `.gitignore` | 730 B | 43 | 43 lines |
| `ACKNOWLEDGMENTS.md` | 4.9 KB | 50 | H1: BYTEX Engine 1.0.1 · Community acknowledgments · Sections: Reported issues and submitted related pull requests; Additional issue reporters; Additional pull request submitters |
| `Bytex.slnx` | 2.4 KB | 41 | 41 lines |
| `CHANGELOG.md` | 193.0 KB | 2715 | H1: Changelog · Sections: [Unreleased]; [1.0.1]; [0.11.0] - Preview; [0.10.0] - 2026-09-30 |
| `CONTRIBUTING.md` | 6.7 KB | 135 | H1: Contributing to BYTEX · Sections: Ground rules; Development workflow; Tests; Project structure |
| `Directory.Build.props` | 1.8 KB | 41 | 41 lines |
| `Directory.Packages.props` | 1.7 KB | 32 | 32 lines |
| `Dockerfile` | 779 B | 21 | 21 lines |
| `LICENSE` | 11.3 KB | 201 | 201 lines |
| `NOTICE` | 271 B | 8 | 8 lines |
| `README.md` | 10.5 KB | 199 | H1: BYTEX · Sections: Community; Why BYTEX; Capabilities; Compatibility and venue checks |
| `SECURITY.md` | 1.4 KB | 34 | H1: Security policy · Sections: Supported versions; Reporting a vulnerability; Scope notes |
| `THIRD-PARTY-NOTICES.md` | 1.3 KB | 25 | H1: Third-party notices |
| `global.json` | 118 B | 7 | Keys: `sdk` |

## Governing `AGENTS.md` Rules

- See [`../../AGENTS.md`](../../AGENTS.md). Do not drop `.md` files inside `bin/` or `obj/`.
