---
name: 2026-11-11 TypeScript Migration
description: Migrated the server from JavaScript to strict TypeScript compiled to dist/, updated every dependency, and released 0.1.1.
tags:
  - agents/history
  - area/server
date: 2026-11-11
related:
  - "[[2026-11-15-rust-migration]]"
---

# 2026-11-11 TypeScript Migration

## Summary

The owner asked every Node.js repository in the organization to move to TypeScript. The server, tests, and init script were converted to strict TypeScript compiled by `tsc` to `dist/`, dependencies were updated to their latest versions, and `0.1.1` was released. The tool surface did not change. Superseded by [[2026-11-15-rust-migration]]. Converted from the former task-memory record during [[2026-12-04-skill-repo-conversion]].

## Tasks

| # | Task | Branch | PR |
|---|------|--------|----|
| 1 | Task record | `plan/typescript` | #6 |
| 2 | Latest dependencies, TypeScript tooling, audit | `build/dependencies` | #7 |
| 3 | tsconfig, conversion, package.json | `refactor/typescript` | #8 |
| 4 | README, wiki, Dockerfile, rules | `docs/typescript` | #9 |
| 5 | Version 0.1.1, changelog | `release/0.1.1` | #10 |

## Changes

- Every `.js` in `src/`, `test/`, and `scripts/` became typed `.ts`; `tsconfig.json` built `src/` to `dist/`.
- `package.json`: `main` and `bin` pointed to `dist/`; `prepare` built on install; `engines` became Node `>=22`.
- The Dockerfile became two stages.
- The rule against a build step was rewritten to allow `tsc`, on the owner's instruction.

## Verification

- 46 tests passed, `npm run typecheck` was clean, and `npm audit` found 0 vulnerabilities.
