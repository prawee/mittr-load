# upstream-auth Specification

## Purpose
Defines how ccLoad manages upstream credentials — API keys, OAuth subscription accounts, and service accounts — including token refresh, quota tracking, and provider wire formats.

## Requirements

### Requirement: API-key channels

The system SHALL support channels backed by a base URL plus API key(s), for official APIs and relay services, and SHALL verify the connection and fetch the model list when auto-filling channel configuration.

#### Scenario: Auto-fill channel configuration

- **WHEN** an administrator pastes a provider base URL and key into the auto-fill form
- **THEN** the system checks the connection and imports the model list

### Requirement: Subscription account channels

The system SHALL support account-based channels for Codex (ChatGPT), Claude, Antigravity, xAI, CodeBuddy, Accio, Qoder, Loomy, Z.ai Coding Plan, and Cursor, via browser authorization or credential import.

#### Scenario: Browser OAuth sign-in

- **WHEN** an administrator authorizes a Codex account in the browser
- **THEN** the system stores the resulting credentials as a channel and serves its models

### Requirement: Vertex AI service accounts

The system SHALL support Google Vertex AI channels by importing a service account key JSON, exchanging it for access tokens, and serving Gemini models.

#### Scenario: Service account import

- **WHEN** an administrator imports a Google Cloud service account key
- **THEN** the system exchanges it for access tokens and lists the account's Gemini models

### Requirement: Token refresh

Where the upstream provider supports it, the system SHALL refresh expired credentials automatically and SHALL disable credentials that are permanently rejected.

#### Scenario: Token expires

- **WHEN** an account channel's access token expires and refresh is supported
- **THEN** the system refreshes the token without administrator action

### Requirement: Quota windows and balances

The system SHALL track quota windows or credit balances per provider for account channels and expose them for routing and cost decisions.

#### Scenario: Quota exhausted

- **WHEN** an account channel's quota window is exhausted
- **THEN** the channel is treated as unavailable for routing until the window resets

### Requirement: Provider wire formats

The system SHALL format upstream requests according to each provider's wire format, including per-provider authentication, and SHALL keep provider snapshots synchronized with the recorded upstream baseline.

#### Scenario: Provider-specific auth

- **WHEN** a request is routed to a channel of a provider with a custom auth scheme
- **THEN** the system applies that provider's authentication and wire format
