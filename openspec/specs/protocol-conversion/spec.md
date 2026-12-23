# protocol-conversion Specification

## Purpose
Defines how ccLoad serves Anthropic, OpenAI, Codex (Responses), and Gemini client protocols on every channel, converts between protocols when they differ, and maps model thinking suffixes.

## Requirements

### Requirement: Four client protocols

The system SHALL accept Anthropic Messages, OpenAI Chat Completions, Codex Responses, and Gemini client protocols on `/v1/*` and `/v1beta/*` endpoints, regardless of the upstream protocol of the selected channel.

#### Scenario: Anthropic client on OpenAI-only channel

- **WHEN** an Anthropic Messages request selects a channel whose upstream only speaks OpenAI protocol
- **THEN** the system converts the request and response to OpenAI protocol and returns an Anthropic-format response to the client

### Requirement: Protocol conversion when protocols differ

The system SHALL convert requests and streamed responses between protocols only when the client protocol and the selected upstream protocol differ.

#### Scenario: Matching protocols

- **WHEN** the client protocol equals the upstream protocol
- **THEN** the request is forwarded without conversion

### Requirement: Responses WebSocket support

The system SHALL support Codex clients connecting over WebSocket for the Responses protocol, while each candidate upstream may use native Codex WebSocket or HTTP/SSE.

#### Scenario: WebSocket client, HTTP upstream

- **WHEN** a Codex client uses a downstream WebSocket and the selected candidate uses HTTP/SSE
- **THEN** the system bridges the WebSocket session to the HTTP/SSE upstream

### Requirement: Model thinking suffix

The system SHALL interpret a model name with a thinking suffix such as `model(high)` or `model(16384)` as the upstream protocol's thinking parameters while routing uses the base model name.

#### Scenario: Suffix routes by base name

- **WHEN** a client requests `claude-sonnet-4-6(high)`
- **THEN** routing matches channels listing `claude-sonnet-4-6` and the upstream request carries high thinking effort

### Requirement: Token counting

The system SHALL treat `/v1/messages/count_tokens` as an auxiliary, non-billable endpoint: it forwards the request to official Anthropic channels when available, and falls back to a local estimate when the model is restricted, no official channel is available, or the upstream attempt fails.

#### Scenario: Count tokens on official Anthropic channel

- **WHEN** a client calls `/v1/messages/count_tokens` and the selected channel targets an official Anthropic origin
- **THEN** the system forwards the request upstream and returns the upstream token count

#### Scenario: Count tokens fallback to local estimate

- **WHEN** a client calls `/v1/messages/count_tokens` and the model is restricted by the token policy, no official Anthropic channel is available, or the upstream attempt fails
- **THEN** the system returns a locally estimated token count and logs it as a count_tokens entry without a channel

### Requirement: Custom request rules

The system SHALL support per-channel header and JSON body rewriting rules and SHALL protect authentication headers from being rewritten.

#### Scenario: Body rewrite rule

- **WHEN** a channel has a JSON body rewrite rule and a matching request is routed to it
- **THEN** the upstream request body reflects the rule while auth headers remain unchanged
