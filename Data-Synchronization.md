# Data Synchronization

The Synchronization Engine is responsible for continuously fetching data and updating the [local database](./local-database) to stay synchronized with the backend, without missing a single event or encountering race conditions.

> ## Server-Side Architecture (CQRS)
>
> The Novyse backend employs a **CQRS** (Command Query Responsibility Segregation) pattern to manage data efficiently across distributed clients. This division creates two distinct layers:
>
> 1.  **Materialized State (Snapshot):** Primary tables (messages, chats, users) representing the current "truth".
> 2.  **Event Pipeline (Mutations):** Chronological logs used to synchronize offline clients without state conflicts.

> ## Why we don't use Timestamps
>
> Timestamps are vulnerable to clock skew and race conditions during high-volume periods. Novyse utilizes a deterministic **Sequential Cursor Pattern** based on auto-incrementing IDs.
>
> The client simply requests "everything that happened after ID X", guaranteeing mathematical consistency: no skipped rows and no duplicated events, even through abrupt disconnects.

## Synchronization Lifecycles

### 1. Initialization

When the app starts with an empty database, it performs a full bootstrap.

| Step  | Action       | Description                                                                                                         |
| :---- | :----------- | :------------------------------------------------------------------------------------------------------------------ |
| **1** | **Request**  | Client calls [GET /user/initialize](https://www.novyse.com/documentation/api/gateway#tag/user/GET/user/initialize). |
| **2** | **Snapshot** | Server provides the full Materialized State (latest messages, active chats, synchronized settings).                |
| **3** | **Baseline** | Server returns the **Maximum Current IDs** for all entities to set local cursors.                                   |

### 2. Update

When the app wakes up or regains connectivity, it fetches only the delta. The server performs a **membership diff** to determine what the client has versus what it should have.

| Step  | Action              | Description                                                                                                                                                    |
| :---- | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **Delta Request**   | Client sends its local chat and user lists (with cursors) via [POST /user/update](https://www.novyse.com/documentation/api/gateway#tag/user/POST/user/update). |
| **2** | **Membership Diff** | Server queries the real memberships and compares them to what the client sent. Missing chats/users are flagged as **new**.                                     |
| **3** | **New Entities**    | For each new chat/user, the server returns the **full object** (same structure as initialization) including all messages for new chats.                        |
| **4** | **Existing Events** | For chats/users the client already has, the server returns only the **events** that occurred after the cursor sent by the client.                              |
| **5** | **Pipeline**        | Data is applied in order: New Chats -> New Users -> Messages -> Chat Events -> User Profile Events -> Local User Events.                                       |

> #### Response Structure
>
> The update response splits chats and users into two sub-objects, while messages remains a flat array:
>
> | Key          | Content                                                                          |
> | :----------- | :------------------------------------------------------------------------------- |
> | chats.new    | Full chat objects (members, pinned messages, eventID) for chats the client lacks |
> | chats.events | Incremental events for chats the client already has                              |
> | users.new    | Full user profiles for users the client lacks                                    |
> | users.events | Incremental profile events for users the client already has                      |
> | messages     | Flat array, all new messages from both new and existing chats                    |
> | local        | Private user events (synchronized settings, pinned chats, favorites)            |

## Network Transport: Ping & Fetch

| Layer            | State      | Behavior                                                                                                           |
| :--------------- | :--------- | :----------------------------------------------------------------------------------------------------------------- |
| **Socket.IO**    | Foreground | Real-time updates. Payloads are processed instantly and trigger UI re-renders via Riverpod and the EventBus.       |
| **Firebase FCM** | Background | "Silent Alarm". FCM wakes the app to execute a background **Update Cycle** before the user opens the notification. |

## Socket.IO Session & Auth Lifecycle

Long-lived WebSocket connections introduce security challenges that standard HTTP request/response auth cannot address. Novyse implements a stateful auth layer on top of Socket.IO to ensure sessions remain valid throughout their entire lifetime.

### Connection & Token Validation

Authentication is enforced at the Socket.IO handshake via a JWT passed in the connection `auth` object. The server verifies the token against the JWKS endpoint, extracts the user identity (`sub`) and session ID (`sid`), and attaches the token expiry (`exp`) directly to the socket. Any handshake failure returns a structured error code rather than a plain string, so the client can act on it programmatically.

> #### Structured Error Codes
>
> All authentication errors carry a machine-readable `code` field in their payload, allowing the client to differentiate between failure modes and respond appropriately:
>
> | Code                     | Trigger                                       | Client Response            |
> | :----------------------- | :-------------------------------------------- | :------------------------- |
> | `AUTH_NO_TOKEN`          | Handshake/refresh with no token               | Reconnect with fresh token |
> | `AUTH_INVALID_TOKEN`     | JWT signature or format invalid               | Reconnect with fresh token |
> | `AUTH_TOKEN_EXPIRED`     | JWT `exp` claim has passed                    | Reconnect with fresh token |
> | `AUTH_IDENTITY_MISMATCH` | Refresh token `sub`/`sid` ≠ socket identity   | Full reconnect             |
> | `AUTH_SESSION_REVOKED`   | Session revoked by the authentication service | Trigger logout flow        |

### In-Band Token Refresh

Access tokens have a 15-minute lifetime. Rather than tearing down and re-establishing the WebSocket connection on every refresh cycle, Novyse sends the new token **over the existing socket** via the `auth:refresh` event.

```
Client                          Server
  │                               │
  │ <--- token nearing expiry --->│
  │                               │
  │  emit("auth:refresh", token)  │
  │-----------------------------> │
  │                               │  verify JWT
  │                               │  assert sub + sid match
  │                               │  reset expiry timer
  │ <--- "auth:refreshed" ------> │
  │     { expiresAt: <epoch> }    │
```

The server asserts that the new token's `sub` (user UUID) and `sid` (session ID) match the values established at handshake, preventing a token-swap attack where a different user's token is injected into an existing connection.

### Server-Side Expiry Timer

On every successful connection or token refresh, the server sets a `setTimeout` calculated as:

```
delay = (token.exp - now) + 30 seconds grace period
```

If no `auth:refresh` is received before the timer fires, the server emits `auth:expired` with the `AUTH_TOKEN_EXPIRED` code and disconnects the socket. The timer is always cleared on disconnect to prevent leaks.

### Real-Time Session Revocation

When a session is revoked (logout, remote session termination, or "revoke all other sessions"), the **Authentication Service** publishes immediately to the `socket-session-revoked` Redis Pub/Sub channel:

```
Authentication Service          Redis           Socket.IO Node(s)
        │                         │                    │
        │  DELETE session from DB │                    │
        │  publish("socket-session-revoked",           │
        │    { userUUID, sessionID })                  │
        │-----------------------> │                    │
        │                         │ -----------------> │
        │                         │                    │  find sockets in
        │                         │                    │  "session:{uuid}:{id}"
        │                         │                    │  emit "auth:session-revoked"
        │                         │                    │  socket.disconnect()
```

This guarantees that **any active socket for a revoked session is disconnected within milliseconds**, regardless of which Socket.IO node it is connected to. The client responds to `auth:session-revoked` by triggering the application logout flow.

> This revocation channel works across the entire horizontally-scaled Socket.IO cluster because the Redis adapter is shared between all nodes.

## The Event Pipeline

While the local database stores the _Materialized State_ (the current snapshot), the server handles changes via an Event Pipeline. Instead of directly mutating the state on the server, we log alterations in event tables.

Crucially, these event logs **never** contain the creation of an entity (e.g., sending a new message), but only track its subsequent modifications over time to ensure eventual consistency across all devices.

> ### Event Payload Structure
>
> Every event delivered through the pipeline includes a _payload_ object. This object contains a **current** field, which holds the exact value of the modification performed (e.g., the new message content, the new avatar UUID, or the updated theme preference). This ensures the client can apply the update directly without additional lookups.

### 1. Chat Events

These events manage the evolution of a conversation. They are synchronized only with users who are currently active members of the chat.

| Event            | Payload                         | Visibility            |
| :--------------- | :------------------------------ | :-------------------- |
| MESSAGE_EDITED   | `{ messageID, content, files }` | **Chat Members Only** |
| REACTION_ADDED   | `{ messageID, reaction }`       | **Chat Members Only** |
| REACTION_REMOVED | `{ messageID, reaction }`       | **Chat Members Only** |
| MESSAGE_DELETED  | `{ messageID }`                 | **Chat Members Only** |
| MESSAGE_PINNED   | `{ messageID }`                 | **Chat Members Only** |
| MESSAGE_UNPINNED | `{ messageID }`                 | **Chat Members Only** |
| MEMBER_JOINED    | `{}`                            | **Chat Members Only** |
| MEMBER_LEFT      | `{}`                            | **Chat Members Only** |

> ### Optimized Message Mutations
>
> To minimize network overhead and protect privacy, Novyse applies specific visibility rules for message history:
>
> - **External Users:** Only receive the **most recent edit event** for any given message, seeing only the "final" state since their last check.
> - **Authors & Admins:** Retain access to the **Full Sequence of Changes**, allowing them to audit the complete history of edits for that specific message.

### 2. User Profile Events

These events track changes to public-facing user data. They power the "Address Book" synchronization, ensuring contacts always see the latest profile data.

| Event            | Payload                  | Visibility |
| :--------------- | :----------------------- | :--------- |
| BIO_CHANGED      | `{ biography }`          | **Public** |
| PICTURE_CHANGED  | `{ profilePictureUUID }` | **Public** |
| BANNER_CHANGED   | `{ bannerPictureUUID }`  | **Public** |
| NAME_CHANGED     | `{ name }`               | **Public** |
| SURNAME_CHANGED  | `{ surname }`            | **Public** |
| BIRTHDAY_CHANGED | `{ birthday }`           | **Public** |
| COLOR_CHANGED    | `{ color }`              | **Public** |
| HANDLE_CHANGED   | `{ handle }`             | **Public** |

> ### History Privacy & Visibility
>
> To protect user privacy, Novyse applies a differential history policy for profile events:
>
> - **External Users:** When a contact fetches updates, they only receive the **most recent event** of each type. They cannot see the history of previous avatars or bios.
> - **Account Owner:** The owner of the account retains access to the **Full Event Log** across all their devices, ensuring their personal history and audit trail are preserved.

### 3. User Events

These events synchronize a user's private configuration and interaction metadata across all their personal devices.

| Event               | Payload                          | Visibility     |
| :------------------ | :------------------------------- | :------------- |
| CHAT_PINNED         | `{ chatUUID, position }`         | **Owner Only** |
| CHAT_UNPINNED       | `{ chatUUID }`                   | **Owner Only** |
| MESSAGE_FAVORITED   | `{ chatUUID, subID, messageID }` | **Owner Only** |
| MESSAGE_UNFAVORITED | `{ chatUUID, subID, messageID }` | **Owner Only** |
| SETTING_UPDATED     | `{ key, value }`                 | **Owner Only** |

---

> By combining ordered execution with cursor-based fetching, Novyse ensures that the local SQLite database is a perfect, eventually-consistent mirror of the server.
