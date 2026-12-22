# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Upgrade busybox in the container image to 1.38.0-r13 or later (`apk upgrade --no-cache busybox busybox-binsh` in the runtime stage). This clears CVE-2026-124747 (high), CVE-2026-38753 and CVE-2026-38755 (medium), and CVE-2025-60876 (low), which the `node:26-alpine` base still ships as busybox 1.38.0-r9.
- Bump `@hono/node-server` from 1.19.x to 2.1.13 (npm override `^2.1.6`; transitive via `@modelcontextprotocol/sdk`) to clear GHSA-rmxm-3fg6-px4f (`serveStatic` double-decodes the request path) and the 2.1.6 fixes for GHSA-jpvv-r467-5p4w and GHSA-qv5m-9pm6-hqp3. Major bump: 2.x needs Node 20 or later, and the MCP HTTP transport API is unchanged. `engines.node` is raised to `>=20.0.0` to match.
- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added

- Response byte budget for compact mode: compacted event responses are now
  capped at `MAX_COMPACT_RESPONSE_CHARS` (40,000 characters as serialized by
  the MCP layer). Over-budget hit lists keep only the first K events that fit
  — response order preserved, all envelope metadata (`hits.total`, `_shards`,
  `_scroll_id`, pagination fields) untouched — and the `note` states how many
  of the fetched events are shown and how to get the rest. Scroll responses
  warn that the server-side cursor has already advanced past trimmed events,
  so the fix is re-querying with a smaller size, not continuing the scroll.
  Per-event compaction alone could not bound total size: production queries
  with `size: 200` returned ~199 KB and `size: 500` ~566 KB, breaking client
  display. `verbose: true` remains a complete bypass (raw, uncapped).

### Changed

- Added `@vitest/coverage-v8` to `devDependencies` (matching the installed
  `vitest@^2` major) so `npm run test:coverage` — run by the `Code Quality` CI
  check — no longer fails with `Cannot find dependency '@vitest/coverage-v8'`.
- Release images are now signed with cosign keyless signing (Sigstore, GitHub OIDC), by digest. The release workflow pin moves to `WYRE-AI/reusable-workflows@4c8ca03`, and the caller grants `actions: read` where it was missing. See "Verifying the image" in the README.

### Fixed

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

- **`saas_alerts_status` and the unknown-tool error advised calling
  `saas_alerts_navigate` to discover tools without qualification.** Conduit
  suppresses `*_navigate` / `*_back` at the gateway (tier filtering lives in
  the grant resolver, which the container cannot see) and replaces them with
  `conduit__my_access`, so that advice pointed callers behind the gateway at
  a tool that returns method-not-found. Both strings now point to
  `conduit__my_access` for gateway callers and keep `saas_alerts_navigate` as
  the standalone-mode discovery path. The tool itself is unchanged.
  (WYRE-AI/conduit#1236)
- `/health` liveness endpoint now returns an unconditional `200` instead of `503`
  when no credentials are present. The Azure Container Apps liveness probe calls
  `GET /health` without credentials, so gating the status code on credentials
  caused the probe to fail and ACA to crash-loop the container. Credential
  presence is still reported in the response body (`credentials.configured`).
  The request-scoped credential handling for `/mcp` is unchanged.
