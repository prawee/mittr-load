# Proposal

## Why

ccLoad has been built and evolved without any formal specifications; its behavior is only documented in README, agent guides, and code. As the project grows and more agents work on it, we need a durable, reviewable spec baseline of the core capabilities so future changes can be proposed against explicit requirements instead of inferred behavior.

## What Changes

- Establish the initial OpenSpec spec baseline by writing main specs for ccLoad's core capabilities, derived from the current implemented behavior (README, `.claude/agent-guide/` contracts, and code).
- No behavior changes: this is documentation-of-record only. The specs describe what the system does today.

## Capabilities

### New Capabilities

- `channel-routing`: Channel/key/URL selection — priority tiers, weights, auto-weights, health-based sorting, model matching, model redirect, multimodal fallback, channel limits (daily cost, RPM, concurrency, time window), and scheduled health checks.
- `failover-cooldown`: Attempt loop with scoped error classification (key/model/channel/client), retry of next candidate before first output byte, soft-error detection (HTTP 200 error bodies, SSE error events, rate limits), and exponential-backoff cooldowns honoring upstream reset times.
- `protocol-conversion`: Serving Anthropic, OpenAI, Codex (Responses), and Gemini client protocols on every channel; protocol conversion when client and upstream differ; Responses WebSocket support; model thinking suffix mapping.
- `upstream-auth`: Upstream credential management — API keys, OAuth account channels (Codex/ChatGPT, Claude, Antigravity, xAI, etc.), Vertex AI service accounts, token refresh, quota windows, and provider wire formats.
- `cost-accounting`: Usage and cost metering — pricing with cache tokens, long-context tiers, `service_tier` multipliers, image generation, OAuth quota cost, and per-channel/per-token cost caps.
- `access-control`: API token authentication for `/v1/*` and `/v1beta/*`, per-token model restrictions, channel allowlist/denylist, concurrency caps, admin password, and read-only token login.
- `privacy-masking`: Placeholder replacement of keys, passwords, personal data, and custom rules before requests leave the gateway, with restoration in HTTP, SSE, and Responses WebSocket replies; per-token in-memory mappings.
- `dynamic-reasoning`: Per-turn reasoning-effort decisions by a decision model, provider presets, decision-channel failover, timeout/error fallback, and client transparency.
- `admin-console`: Web admin console and Admin API — channel management, token management, logs, dashboard metrics, request abort, debug logs, model testing workbench, and CSV import/export.

### Modified Capabilities

None — this is the initial baseline; no existing specs are modified.

## Impact

- New files under `openspec/specs/` only. No code, API, or dependency changes.
- Future changes will be validated against these specs.