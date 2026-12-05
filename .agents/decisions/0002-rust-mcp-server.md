---
name: 0002 Rust MCP Server
description: The set is served by one Rust binary on rmcp and axum, with content/ embedded at compile time.
tags:
  - agents/decision
date: 2026-11-15
status: superseded
related:
  - "[[0003-ship-as-skill-plugin]]"
---

# 0002 Rust MCP Server

> [!note] Superseded
> Replaced by [[0003-ship-as-skill-plugin]]: the server is removed and the set ships as skills.

## Context

The owner asked every repository to move to Rust on the official MCP Rust SDK.

## Decision

One crate and one binary, `lxagents-agentic`; no arguments means serve over stdio; `build.rs` embeds `content/`; HTTP off loopback requires `MCP_AUTH_TOKEN`.

## Consequences

- Clients ran `target/release/lxagents-agentic`; a content change needed a rebuild.

## Evidence

- [[2026-11-15-rust-migration]]
