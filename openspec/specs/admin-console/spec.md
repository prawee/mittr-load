# admin-console Specification

## Purpose
Defines the web admin console and Admin API: channel and token management, logs, dashboard metrics, request control, debug capture, model testing, and CSV import/export.

## Requirements

### Requirement: Channel management

The system SHALL provide an admin console for adding, editing, testing, and removing channels, including fetching model lists and setting redirect targets.

#### Scenario: Test channel

- **WHEN** an administrator clicks Test on a channel
- **THEN** the system verifies the channel responds and reports the result

### Requirement: Token management

The system SHALL provide an admin console page for creating, listing, and revoking API tokens with their limits.

#### Scenario: Revoke token

- **WHEN** an administrator revokes a token
- **THEN** requests using that token are rejected immediately

### Requirement: Request logs

The system SHALL log every request with its routing outcome, failure reasons, and token usage, viewable in the admin console.

#### Scenario: Failed request logged

- **WHEN** a request fails on all candidates
- **THEN** the logs page shows each attempt's failure reason

### Requirement: Dashboard metrics

The system SHALL show active requests, trends, token usage, time to first byte, cost by channel/model/token, and process metrics (CPU, RSS, GC) in the dashboard.

#### Scenario: Dashboard view

- **WHEN** an administrator opens the dashboard
- **THEN** current metrics and cost breakdowns are displayed

### Requirement: Abort in-flight request

The system SHALL allow an administrator to abort an in-flight request via `POST /admin/active-requests/:request_id/abort`. When the response has not been committed, the system SHALL terminate the current upstream and switch to the next candidate channel (logged as 502); when the response has already been committed, the system SHALL terminate both sides without replay (logged as 599).

#### Scenario: Abort before commit

- **WHEN** an administrator aborts a request before any response byte is sent
- **THEN** the system switches to the next candidate channel and logs a 502

#### Scenario: Abort after commit

- **WHEN** an administrator aborts a request after streaming has started
- **THEN** the system terminates the request and logs a 599

### Requirement: Debug logs

The system SHALL support capturing raw upstream requests and responses with sensitive headers masked.

#### Scenario: Debug capture

- **WHEN** debug logging is enabled for a request
- **THEN** the raw upstream exchange is stored with sensitive headers masked

### Requirement: Model testing workbench

The system SHALL provide a workbench to test models by channel, by model, or in a chat, with image upload, reasoning level, built-in search, and image generation.

#### Scenario: Chat test

- **WHEN** an administrator sends a message in the chat workbench
- **THEN** the system routes it through the selected channel and streams the reply

### Requirement: CSV import and export

The system SHALL support CSV import and export of channel configuration, and SHALL warn that exports contain upstream credentials.

#### Scenario: Export channels

- **WHEN** an administrator exports channels
- **THEN** the system produces a CSV file including channel credentials
