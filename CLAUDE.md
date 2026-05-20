# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An MCP (Model Context Protocol) server that bridges Claude Desktop to Graylog. It exposes 8 tools for searching logs, tracing distributed requests, and running composite incident analysis — all via the Graylog REST API. The package is published to npm as `graylog-mcp` and runs via stdio transport.

## Commands

```bash
# Run (requires BASE_URL and API_TOKEN env vars)
npm start

# Development with auto-reload
npm run dev

# Run all tests (no dependencies required)
npm test

# Unit tests only (no Graylog instance needed)
npm run test:unit

# Integration tests (requires live Graylog)
INTEGRATION_TESTS=true BASE_URL=https://graylog.example.com API_TOKEN=xxx npm run test:integration

# Watch mode
npm run test:watch

# Syntax check both source files
npm run lint

# Build (lint + unit tests) — runs automatically before publish
npm run build

# Publish to npmjs (bumps version, runs build, then publishes)
npm run release:patch   # x.y.Z
npm run release:minor   # x.Y.0
npm run release:major   # X.0.0
```

Tests use Node.js's built-in `--test` runner. No Jest, no Mocha.

## Architecture

Two source files:

- **`src/index.js`** — the entire MCP server: config validation, HTTP client (`graylogRequest`), MCP server setup, all 8 tool definitions (schema + handler), and the `dispatchTool` router. Starts by calling `validateEnvironment()` which exits if `BASE_URL` or `API_TOKEN` are missing.
- **`src/helpers.js`** — validation and formatting utilities exported for direct testing: `isValidISO8601`, `validateTimeRange`, `validateQuery`, `validateStreamId`, `validateRangeSeconds`, `validateLimit`, `formatError`, `formatMessages`, `DEFAULT_FIELDS`.

The split exists specifically so tests can import helpers without spinning up the full MCP server.

## Tools and their Graylog API mapping

| MCP Tool | Graylog endpoint | Notes |
|---|---|---|
| `search_logs_absolute` | `GET /api/search/universal/absolute` | ISO 8601 from/to |
| `search_logs_relative` | `GET /api/search/universal/relative` | range in seconds |
| `trace_request` | `GET /api/search/universal/absolute` | query: `trace_id:<id>`, groups by service client-side |
| `get_surrounding_logs` | `GET /api/search/universal/absolute` | expands timestamp ± windowSeconds |
| `aggregate_logs` | `GET /api/search/universal/{abs,rel}` | fetches `fields=<field>` only, aggregates client-side (Graylog 5.x dropped the native terms endpoint) |
| `analyze_incident` | 3× absolute searches | trace hop chain → anchor selection (in-memory) → pod-scoped surrounding logs → service error baseline |
| `list_streams` | `GET /api/streams` | filters out default streams |
| `get_system_info` | `GET /api/system` | connectivity check |

## Key design decisions

- **Auth**: Graylog API token auth uses `username=<token>`, `password="token"` (HTTP Basic). This is Graylog's convention.
- **`aggregate_logs` is client-side**: The Graylog 5.x terms-aggregation endpoints were removed. The tool requests only the target field via `fields=<field>` to minimize bandwidth, then counts in-memory.
- **`analyze_incident` internal fan-out**: Executes 3 HTTP requests in sequence (no parallelism) and returns one aggregated result. Anchor is the first ERROR/CRITICAL/FATAL hop, or the first hop chronologically. Pod-scoping for surrounding logs avoids multi-tenant noise on shared EC2 hosts.
- **Observability**: All tool dispatches emit structured `tool_call`/`tool_done`/`tool_error` lines to stderr. Stdout is reserved for the MCP JSON-RPC protocol.
- **`formatMessages`**: Strips all `gl2_*` fields (Graylog internal metadata) from every message object.
- **ESM**: `"type": "module"` in package.json — all imports use `.js` extensions.

## Test structure

```
test/
├── helpers.test.js       # Unit tests for src/helpers.js exports
├── validation.test.js    # Edge cases for all validators
├── mcp-protocol.test.js  # MCP ListTools / CallTool protocol compliance (mocks axios)
└── integration.test.js   # Live Graylog calls (skipped unless INTEGRATION_TESTS=true)
```

## Environment variables

| Variable | Purpose |
|---|---|
| `BASE_URL` | Graylog server root URL (no trailing slash) |
| `API_TOKEN` | Graylog API token value |
| `EXTRA_HEADER_*` | Any env var with this prefix is sent as an HTTP header on every request. Suffix (with `_` → `-`) becomes the header name. E.g. `EXTRA_HEADER_X_ORG_ID=abc` → `X-Org-Id: abc` |
| `INTEGRATION_TESTS` | Set to `true` to enable integration tests |
