# MCP server architecture

This document is the public-facing architecture overview of BetterKey's Model Context Protocol (MCP) server. A
Production Deployment workflow in the private BetterKey repository syncs this file into
[`CMLabsLLC/betterkey-mcp`](https://github.com/CMLabsLLC/betterkey-mcp) at `docs/architecture.md`, so the public
server repository always carries the same architecture description that shipped with the live service.

Internal companion documents remain in the private repository and are not copied here:

- The full system boundary description, the exhaustive API surface, deliberate exclusions, and operational notes.
- The npm release runbook for the server.
- The architecture-doc sync runbook.

## System

```mermaid
flowchart LR
    owner[Vehicle owner]

    subgraph phone[iPhone]
        app[BetterKey app]
    end

    subgraph host[MCP host]
        agent[AI agent]
        server[betterkey-mcp stdio server]
    end

    subgraph backend[BetterKey backend]
        api[Go API]
        store[(Firestore: ownership, API-key digests)]
    end

    owner -->|Signs in and mints an API key| app
    owner -->|Pastes the API key into the MCP host config| server
    agent -->|JSON-RPC over stdio| server
    server -->|HTTPS to /v1/* with the API key| api
    api --- store
```

## Tool lifecycle

```mermaid
sequenceDiagram
    actor Owner
    participant Agent as AI agent
    participant Server as betterkey-mcp
    participant API as BetterKey API

    Owner->>Agent: Natural-language request
    Agent->>Server: tools/call with validated arguments
    Server->>Server: Zod-validate arguments and encodeURIComponent path segments
    Server->>API: HTTPS with Authorization Bearer bk_...
    API->>API: Check ownership, subscription, rate limit, scope
    API-->>Server: JSON response or typed error
    Server-->>Agent: Tool result
    Agent-->>Owner: Narrated outcome
```

The MCP host launches the server as a local subprocess and speaks JSON-RPC to it over stdio. The server never calls
the vehicle manufacturer's API directly; every request goes to the BetterKey backend's existing `/v1/*` HTTP surface
over HTTPS, authenticated with a `bk_...` API key that the owner mints in the iOS app. Every call runs through the
same server-side ownership, subscription, and rate-limit checks as the iOS app and the Homebridge plugin.

## Tools

Six tools are exposed over stdio:

| Tool | What it does | API-key scope required |
| --- | --- | --- |
| `list_vehicles` | Lists the owner's connected vehicles (id, make, model, color). | `telemetry.read` |
| `get_vehicle_telemetry` | Returns the latest windows, odometer, fuel, and battery snapshot with per-signal `oemUpdatedAt` and an `isStale` flag. | `telemetry.read` |
| `get_vehicle_capabilities` | Identity, which signals have fresh data right now, and known upstream quirks the agent should respect. | `telemetry.read` |
| `lock_vehicle` | Lock the vehicle. **Destructive**. The agent must obtain explicit human confirmation. Returns `confirmation: "confirmed"` or `"unconfirmed"`. | `vehicle.command` |
| `unlock_vehicle` | Unlock the vehicle. **Destructive**, with the same confirmation and confirmation-status semantics as `lock_vehicle`. | `vehicle.command` |
| `get_vehicle_location` | Current OEM-reported location. Location-sensitive; coordinates are never logged by the server. | `vehicle.command` |

## Components

| Where | What it holds |
| --- | --- |
| iPhone | The user's Firebase auth session; the authority to mint, list, and revoke API keys |
| MCP host | A single `bk_...` API key in the host's env; no other BetterKey state |
| Backend | Vehicle ownership records; digests of issued API keys; command audit entries |

The MCP server itself is stateless between calls. It holds the API key in process memory for the lifetime of the host
subprocess, validates every tool argument with [Zod](https://zod.dev), and interpolates path segments with
`encodeURIComponent`. `fetch` is called with `redirect: "manual"` so redirects fail closed. Request timeouts default
to 20 seconds and honor `Retry-After` on 429.

## How the server authenticates

The iPhone app authenticates to the backend with the user's Firebase session. It uses this session to mint, list, and
revoke API keys. An API key cannot create, enumerate, or revoke other keys; only a Firebase-authenticated iPhone
session can.

The MCP server authenticates with `Authorization: Bearer bk_...`. A key minted from the iOS app today holds
`telemetry.read + vehicle.command` by default, enough to drive every tool. An owner who would rather keep this bridge
read-only can mint a scope-restricted key via `POST /v1/account/api-keys`; a read-only key calling a command tool
returns a tool-level `insufficient_scope` error naming the missing scope. The read path requires an active BetterKey
subscription in addition to a valid, unrevoked key, and is rate-limited per key.

## What the server never does

- It does not read Firestore directly.
- It does not hold a vehicle-manufacturer OAuth token.
- It does not call the vehicle manufacturer's API itself.
- It does not expose any way to bypass BetterKey's ownership, subscription, scope, or rate-limit checks. Those run
  server-side on every call.
- It does not log coordinates returned by `get_vehicle_location`.
- It does not write the API key to tool output or error messages.
- It does not persist anything across host restarts. Rotating a key means deleting it in the iOS app, minting a new
  one, updating the host config, and restarting the host.

## Known upstream quirks

The `get_vehicle_capabilities` tool returns a `knownQuirks` list so agents can respect vehicle-specific limitations
without over-reporting:

- `isLockedWebhookUnreliable`. The vehicle's upstream lock-state webhook is defective at the provider level; any lock
  state reported here is last-known, not live. `lock_vehicle` and `unlock_vehicle` reflect this by returning
  `confirmation: "unconfirmed"` when the OEM acknowledgement is unavailable; the command was accepted by BetterKey
  but the automaker's confirmation is not. The agent should surface this distinction to the owner rather than claim
  the physical actuator moved.
- `statusEndpointReturns501`. There is no engine-run-state (on or off) tool for the vehicle.

## Limitations

- The server is a local stdio process. It is only reachable from the MCP host that launched it; there is no network
  listener and no multi-user surface.
- Agent-host access to the owner's vehicle data lasts only as long as the API key is valid. Deleting the key in the
  iOS app revokes it immediately; all subsequent tool calls return `401 unauthorized`.
- The `bk_...` API key is as sensitive as a password. Anyone with the key can call any tool the key's scopes allow,
  which on a default-minted key includes `lock_vehicle` and `unlock_vehicle`, until the key is revoked.
- MCP hosts store server configuration in plain text on the host. Anyone with filesystem access to the host can read
  the stored API key.
