# access-control Specification

## Purpose
Defines how ccLoad authenticates clients with API tokens, restricts what each token may use, and manages the admin password and console login.

## Requirements

### Requirement: API token authentication

The system SHALL require a valid ccLoad API token for `/v1/*` and `/v1beta/*` requests and SHALL return 401 for requests without or with an invalid token.

#### Scenario: Missing token

- **WHEN** a request to `/v1/messages` carries no Authorization token
- **THEN** the system returns 401 without contacting any upstream

### Requirement: Upstream credentials hidden

The system SHALL keep upstream keys and account credentials inside the gateway; clients SHALL only ever use ccLoad API tokens.

#### Scenario: Client cannot see upstream key

- **WHEN** a client inspects any request or response through ccLoad
- **THEN** no upstream credential is exposed

### Requirement: Per-token restrictions

The system SHALL enforce per-token model restrictions, channel allowlist/denylist, concurrency caps, and an optional RPM limit (`rpm_limit`, 0 means unlimited) using a sliding 60-second window per token.

#### Scenario: Token model restriction

- **WHEN** a token restricted to specific models requests a model outside its list
- **THEN** the system rejects the request

#### Scenario: Token RPM exceeded

- **WHEN** a token with `rpm_limit` set sends more requests than the limit within a 60-second window
- **THEN** the system returns 429 with `Retry-After` and a `token_rpm_exceeded` error code

### Requirement: Admin password required

The system SHALL require the `CCLOAD_PASS` admin password to start and SHALL use it to authenticate the web admin console.

#### Scenario: Service starts without password

- **WHEN** the service starts without `CCLOAD_PASS` set
- **THEN** the service exits immediately

### Requirement: Read-only token login

When an administrator enables `api_token_login_enabled` (off by default), the system SHALL allow an API token to sign in to the web console and see only its own usage; channel information SHALL stay hidden unless `api_token_show_channels` is enabled.

#### Scenario: Token login with channels hidden

- **WHEN** a token signs in to the console while `api_token_show_channels` is disabled
- **THEN** the console shows the token's own usage but no channel information
