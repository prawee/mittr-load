# channel-routing Specification

## Purpose
Defines how ccLoad selects channels, keys, and upstream URLs for each request based on the requested model, priority tiers, weights, health, and channel limits.

## Requirements

### Requirement: Model-based channel matching

The system SHALL select only channels whose model list contains the requested model name. If no channel lists the model, the request SHALL fail with a model-not-found error.

#### Scenario: Request for a listed model

- **WHEN** a client requests a model that at least one channel lists
- **THEN** the system routes the request to a candidate channel serving that model

#### Scenario: Request for an unlisted model

- **WHEN** a client requests a model that no channel lists
- **THEN** the system returns a model-not-found error without forwarding upstream

### Requirement: Priority-tier routing

The system SHALL select channels by priority tier: channels in a higher tier SHALL be preferred, and a lower tier SHALL be used only when no channel in a higher tier is available.

#### Scenario: Higher tier available

- **WHEN** both a high-priority and a low-priority channel can serve the model
- **THEN** the system selects a channel from the high-priority tier

#### Scenario: Higher tier exhausted

- **WHEN** every channel in the high-priority tier is cooling down or excluded by limits
- **THEN** the system falls back to channels in the lower tier

### Requirement: Weighted selection within a tier

Within the same priority tier, the system SHALL distribute requests across channels by channel weight using smooth weighted round-robin. Channel weight ranges from 0 to 10000; weight 0 means auto weight (the number of usable keys).

#### Scenario: Two channels with different weights

- **WHEN** two channels in the same tier have weights 3 and 1
- **THEN** approximately three quarters of requests go to the first channel

### Requirement: Health-score sorting mode

When the `enable_health_score` setting is on, the system SHALL sort candidate channels by an effective health score (priority minus failure and time-to-first-byte penalties) instead of weighted round-robin. The default is off, using smooth weighted round-robin.

#### Scenario: Health scoring enabled

- **WHEN** `enable_health_score` is true and multiple channels can serve the model
- **THEN** the system selects the channel with the highest effective health score

### Requirement: Session affinity

The system SHALL bind a session to the last successful channel and key for Anthropic Messages and Codex Responses requests, with a one-hour TTL, and SHALL prefer that binding on subsequent requests when the bound channel is still a top-tier candidate and the bound key is still usable.

#### Scenario: Same session repeats

- **WHEN** a session with an existing binding sends another request and the bound channel is still a top-tier candidate
- **THEN** the system routes to the bound channel and key instead of normal selection

#### Scenario: Bound channel cooled down

- **WHEN** the bound channel enters cooldown
- **THEN** the system selects a channel by normal routing and rebinds on the next success

### Requirement: Cooldown fallback when all channels cool

When every candidate channel is in cooldown, the system SHALL, if `cooldown_fallback_enabled` is true (default), select the channel that recovers earliest instead of rejecting the request. Channels outside their availability time window SHALL never be selected by this fallback.

#### Scenario: All channels cooling, fallback enabled

- **WHEN** all candidate channels are in cooldown and `cooldown_fallback_enabled` is true
- **THEN** the system routes to the channel with the earliest recovery time

#### Scenario: All channels cooling, fallback disabled

- **WHEN** all candidate channels are in cooldown and `cooldown_fallback_enabled` is false
- **THEN** the system returns a no-available-upstream error

### Requirement: Auto weight when unset

When a channel weight is not explicitly set, the system SHALL compute it automatically from the number of currently usable keys of that channel.

#### Scenario: Channel weight unset

- **WHEN** a channel has no explicit weight and has 4 usable keys
- **THEN** its effective weight equals 4

### Requirement: Key priority and weight within a channel

Within a channel, the system SHALL select keys by key priority tier, and within a tier by key weight; keys without explicit weight SHALL share the tier equally.

#### Scenario: Key tier fallback

- **WHEN** all keys in the higher key tier are cooling down
- **THEN** the system uses a key from the lower key tier

### Requirement: URL selection with latency weighting

A channel MAY list multiple upstream URLs; the system SHALL select among them with latency weighting and SHALL apply independent per-URL cooldowns.

#### Scenario: One URL cooling down

- **WHEN** one URL of a channel is in cooldown
- **THEN** the system selects another URL of the same channel without cooling the whole channel

### Requirement: Multimodal fallback

When a request contains images or files and the matched model is not a vision model, the system SHALL move the request to a configured fallback model before routing.

#### Scenario: Image request on non-vision model

- **WHEN** a request with an image targets a model that does not support vision and a fallback model is configured
- **THEN** the system routes the request using the fallback model

### Requirement: Channel limits exclude from routing

The system SHALL take a channel out of routing without cooling it down when it exceeds its configured daily cost limit, RPM limit, concurrency limit, or is outside its availability time window.

#### Scenario: Channel at daily cost limit

- **WHEN** a channel has reached its configured daily cost limit
- **THEN** the channel is excluded from candidate selection but is not marked as cooling down

### Requirement: Scheduled health checks

The system SHALL run background scheduled checks that probe channels and mark unreachable channels as unhealthy for routing.

#### Scenario: Scheduled check detects failure

- **WHEN** a scheduled check finds a channel unreachable
- **THEN** the channel is excluded from routing until it recovers
