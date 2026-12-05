---
name: 2026-11-15 Rust Migration
description: Rewrote the server in Rust on the official MCP Rust SDK with axum for HTTP, keeping the tool surface, and released 0.1.2.
tags:
  - agents/history
  - area/server
date: 2026-11-15
related:
  - "[[0002-rust-mcp-server]]"
---

# 2026-11-15 Rust Migration

## Summary

The owner asked every repository in the organization to move to Rust on `rmcp` with `axum`. The plan was recorded on 2026-11-14 and the work landed on 2026-11-15 as `0.1.2`: one binary, `lxagents-agentic`, with `content/` embedded at compile time. The tool surface and HTTP security model did not change. Superseded by [[2026-12-04-skill-repo-conversion]]. Converted from the former task-memory record during that conversion.

## Tasks

| # | Task | Branch | PR |
|---|------|--------|----|
| 1 | Task record | `plan/rust` | #11 |
| 2 | Rust server, tests, Dockerfile; TypeScript removed | `refactor/rust` | #12 |
| 3 | README, wiki, rules | `docs/rust` | #13 |
| 4 | Version 0.1.2, changelog | `release/0.1.2` | #14 |

## Changes

- Added `Cargo.toml`, `Cargo.lock`, `build.rs`, `src/**/*.rs`, `tests/*.rs`, and `rustfmt.toml`.
- Removed the TypeScript sources, tests, `package.json`, lockfile, `tsconfig` files, and `scripts/init`.
- The Dockerfile built on `rust:1-bookworm` and ran on `debian:bookworm-slim`.

## Decisions

- One binary; no arguments means serve over stdio: [[0002-rust-mcp-server]].
- `MCP_CLUSTER_WORKERS` became a thread count; no CI workflow was added.

## Verification

- Formatting, lints, 59 tests, and the release build passed; a stdio client got identical results from the TypeScript and Rust builds.
