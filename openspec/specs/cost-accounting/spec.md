# cost-accounting Specification

## Purpose
Defines how ccLoad meters token usage and cost per request, applies pricing rules, and enforces cost caps per channel and per token.

## Requirements

### Requirement: Per-request cost accounting

The system SHALL record token usage and cost for every request, including pricing for cache reads and writes, long-context tiers, OpenAI `service_tier` multipliers, and image-generation tool billing.

#### Scenario: Cache read pricing

- **WHEN** a response includes cached input tokens
- **THEN** the recorded cost applies the cache-read price rather than the standard input price

### Requirement: OAuth quota cost

For account channels, the system SHALL compute a standard cost per credential aligned with upstream quota windows, covering 5-hour, weekly, and monthly windows, persisted in a dedicated quota-cost ledger.

#### Scenario: Weekly quota cost

- **WHEN** an account credential consumes requests within a weekly quota window
- **THEN** the system accumulates a standard cost for that window in the ledger

### Requirement: Per-channel daily cost cap

The system SHALL enforce a per-channel daily cost cap and SHALL stop routing to the channel once the cap is reached for the day.

#### Scenario: Channel cap reached

- **WHEN** a channel's accumulated cost for the day reaches its cap
- **THEN** the channel is excluded from routing until the next day

### Requirement: Per-token cost caps

The system SHALL enforce per-token cost limits over total, daily, or monthly periods and SHALL reject or fail requests that would exceed the limit. A token with any cost limit enabled SHALL also have a positive `max_concurrency`. Limits allow overshoot by at most one in-flight request.

#### Scenario: Token budget exceeded

- **WHEN** a request would push a token's cost past its configured limit
- **THEN** the system rejects the request with a budget error

### Requirement: Cost visibility

The system SHALL expose cost broken down by channel, model, and token in the admin console and logs.

#### Scenario: Cost by model

- **WHEN** an administrator views cost statistics
- **THEN** the console shows cost aggregated per model
