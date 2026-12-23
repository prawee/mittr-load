# failover-cooldown Specification

## Purpose
Defines how ccLoad retries failed upstream attempts, classifies failures by scope, and cools down failed keys, models, or channels so client sessions keep running.

## Requirements

### Requirement: Retry before first output byte

When an upstream attempt fails before any output reaches the client, the system SHALL retry the next candidate channel/key/URL automatically.

#### Scenario: First attempt fails before streaming

- **WHEN** the first candidate upstream fails before sending any response byte
- **THEN** the system retries the next candidate and the client receives only the successful response

### Requirement: No retry after output started

Once output has begun streaming to the client, the system SHALL NOT silently retry another candidate for the same request.

#### Scenario: Failure mid-stream

- **WHEN** an upstream fails after output has already been sent to the client
- **THEN** the system ends the request with an error rather than switching candidates

### Requirement: Scoped error classification

The system SHALL classify upstream failures as key-level, model-level, channel-level, or client-level, and SHALL skip only the failed scope when retrying.

#### Scenario: Key-level failure

- **WHEN** one key of a channel is rejected
- **THEN** the system cools down that key only and other keys of the channel remain available

### Requirement: Soft-error detection

The system SHALL treat HTTP 200 responses carrying an error body, SSE `error` events with explicit rate limits, and quota errors as failures that trigger the same failover path as transport errors.

#### Scenario: Error disguised as HTTP 200

- **WHEN** an upstream returns HTTP 200 with an error body
- **THEN** the system treats the attempt as failed and retries the next candidate

### Requirement: Exponential-backoff cooldown

The system SHALL cool down a failed scope with exponential backoff and SHALL honor explicit upstream reset times when the upstream provides them.

#### Scenario: Upstream provides reset time

- **WHEN** a rate-limited upstream response includes a reset time
- **THEN** the cooldown lasts until that reset time instead of the default backoff

### Requirement: Model-aware cooldown

A failing model SHALL cool down independently; other models on the same channel SHALL remain available. The channel SHALL cool down only when every configured model or every enabled key is cooling.

#### Scenario: One model failing

- **WHEN** one model on a channel keeps failing
- **THEN** only that model is cooled down and other models on the channel keep serving

### Requirement: Client errors are not retried

The system SHALL NOT retry a request when the failure is caused by the client, such as an invalid token or malformed request.

#### Scenario: Invalid client token

- **WHEN** a request arrives with an invalid API token
- **THEN** the system returns an authentication error without attempting any upstream

### Requirement: Same-channel retries

The system SHALL support a per-channel `same_channel_retries` setting (0–10, default 0): when a model- or channel-level failure occurs before the response is committed, network errors and 5xx errors (except 596) SHALL be retried in place on the same channel up to N times. Cooldowns registered during retries are committed only when the retries are exhausted.

#### Scenario: Transient network error with retries configured

- **WHEN** a channel with `same_channel_retries` set to 2 hits a network error before response commit
- **THEN** the system retries on the same channel up to 2 more times before switching channels

### Requirement: Client cancellation is not a failure

The system SHALL treat a client disconnect (HTTP 499) as a cancellation: it SHALL NOT count it as a failure, SHALL NOT apply cooldown, and SHALL NOT switch channels.

#### Scenario: Client disconnects mid-request

- **WHEN** the client disconnects while the request is in flight
- **THEN** the system logs a 499 entry without cooling down any scope
