# dynamic-reasoning Specification

## Purpose
Defines how ccLoad chooses per-turn reasoning effort with a decision model, transparently to clients, with failover and safe fallbacks when decisions fail.

## Requirements

### Requirement: Per-turn decision

When dynamic reasoning effort is enabled for a model, the system SHALL use a decision model to judge each turn and pick the reasoning level, writing it into the thinking parameters of the protocol actually sent upstream.

#### Scenario: Easy turn

- **WHEN** a decision model judges a turn as a quick follow-up
- **THEN** the upstream request carries a low reasoning level

### Requirement: Level clamping

The system SHALL clamp the chosen level to the levels the model supports and SHALL offer `max` only when the model's catalog lists it.

#### Scenario: Unsupported level

- **WHEN** the decision model selects a level the target model does not support
- **THEN** the system sends the closest supported level

### Requirement: Client-explicit levels skip the judge

When a client explicitly sets a level such as `model(high)`, `model(none)`, or a numeric budget, the system SHALL skip the decision model and use the client's level.

#### Scenario: Explicit level

- **WHEN** a client requests `model(high)`
- **THEN** no decision call is made and high effort is sent upstream

### Requirement: Decision channel failover

The system SHALL route decision models across configured decision channels by priority, health, and cooldown, and SHALL retry within the shared decision timeout (2 seconds by default, configurable 0.1–10 seconds).

#### Scenario: Decision channel down

- **WHEN** the first decision channel times out
- **THEN** the system retries another decision channel within the shared timeout

### Requirement: Failures never hold up the request

On a decision timeout, error, or low-confidence answer, the system SHALL keep the session's previous level or send the request as is, without delaying the request.

#### Scenario: Decision timeout

- **WHEN** the decision model does not answer within the timeout
- **THEN** the request proceeds with the previous level or unmodified

### Requirement: Observable decisions

The system SHALL record each decision's suggested level, confidence, difference from the client's level, and the decision call cost in request logs. Decision calls are logged as `log_source=proxy` with `client_protocol=system_one` and are not counted against the client token's cost or concurrency budgets.

#### Scenario: Decision logged

- **WHEN** a dynamic reasoning decision is made
- **THEN** the request log shows the suggested level, confidence, delta, and decision cost

### Requirement: Opt-in per model

The system SHALL let administrators pick which request models are covered, with changes applying immediately without restart, and SHALL list only models with at least two reasoning levels in the catalog.

#### Scenario: Single-level model not listed

- **WHEN** an administrator opens the dynamic reasoning settings
- **THEN** models with fewer than two reasoning levels are not offered
