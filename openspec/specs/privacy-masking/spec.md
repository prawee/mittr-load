# privacy-masking Specification

## Purpose
Defines how ccLoad replaces sensitive text with placeholders before requests leave the gateway and restores them in responses, keeping secrets away from upstreams.

## Requirements

### Requirement: Outbound masking

When privacy redaction is enabled, the system SHALL replace keys, passwords, personal data, and custom word lists or rules with placeholders before the request is sent upstream.

#### Scenario: API key in prompt

- **WHEN** a request body contains a recognizable API key and redaction is enabled
- **THEN** the upstream receives the placeholder instead of the key

### Requirement: Inbound restoration

The system SHALL restore placeholders to their original text in HTTP, SSE, and Responses WebSocket replies.

#### Scenario: Placeholder in streamed reply

- **WHEN** an SSE reply contains a placeholder produced by masking
- **THEN** the client receives the original sensitive text restored

### Requirement: Per-caller isolated mappings

The system SHALL keep masking mappings isolated per caller token and SHALL store them in memory only, never persisting them.

#### Scenario: Two tokens masked separately

- **WHEN** two different tokens send requests containing the same secret
- **THEN** each token's mappings are independent and no mapping is written to disk

### Requirement: Masking is best-effort

The system SHALL treat masking as best-effort: it handles recognizable text only and MAY miss or over-match, and SHALL NOT present it as a replacement for access control.

#### Scenario: Unrecognizable secret

- **WHEN** a secret does not match any masking rule
- **THEN** the request is forwarded unchanged and the secret may reach the upstream

### Requirement: Block-on-hit mode

When `privacy_redaction.block_kinds` is configured, the system SHALL block the request with a 400 error when the request body matches any of the listed hit kinds, without retrying or cooling down any channel.

#### Scenario: Blocked hit kind

- **WHEN** a request body contains a match of a kind listed in `block_kinds`
- **THEN** the system returns a 400 error and does not forward the request upstream

### Requirement: Per-token privacy mode override

The system SHALL allow each API token to override the global privacy redaction switch with its own `privacy_mode` (`on`, `off`, or empty to follow the global setting).

#### Scenario: Token disables masking

- **WHEN** global redaction is on and a token has `privacy_mode` set to `off`
- **THEN** requests with that token are forwarded without masking
