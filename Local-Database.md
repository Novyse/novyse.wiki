# Local Database & Persistence Architecture

In Novyse, the local database is the absolute core of the application experience. The application is built from the ground up to be **Offline-First**, ensuring a seamless, resilient, and responsive UI across Mobile (iOS, Android), Desktop (Linux, macOS, Windows), and Web regardless of network conditions.

---

## Data Persistence & Single Source of Truth

While the user interface is reactive and fluid, the **Single Source of Truth for persistence** is exclusively the local SQLite database.

- **Persistent Home:** Every entity received from the backend (messages, chats, members, files, profiles) is materialized into SQLite before or concurrently as it is marked as processed.
- **No Direct API Reads:** The UI never queries remote REST endpoints to paint components; it reads directly from local repositories or cached Riverpod stores populated from SQLite.
- **Resilient Recovery:** Because all application state is persisted locally, Novyse can recover instantly from crashes, process mutations while offline, and boot seamlessly without a network connection.

---

## Reactive UI & State Management

To provide an instantaneous desktop-class feel, Novyse pairs SQLite persistence with Flutter's state management and an asynchronous event pipeline:

- **Real-Time Event Ingestion:** When the application is active, it receives streaming WebSocket events over **Socket.io**.
- **Typed Event Bus:** Incoming payloads are parsed into strongly typed event classes (e.g., `MessageNewEvent`, `ReactionAddedEvent`, `ChatUpdatedEvent`) and emitted on an application-wide Dart stream bus (`EventBus`).
- **Riverpod Stores:** UI widgets subscribe to **Riverpod** notifiers (`MessageListNotifier`, `ChatListNotifier`, `ActiveChatNotifier`, `UserStoreNotifier`, `StatusStoreNotifier`). Notifiers listen to the `EventBus` and update in-memory state immediately for zero-latency UI re-rendering.
- **Background Persistence:** While Riverpod renders the live state to Flutter widgets, the synchronization and queue engines write changes to SQLite in the background using transactions and batch operations.

```text
  ┌──────────────────────────────────────────────────────────────┐
  │                    Flutter UI (Widgets)                      │
  └─────────────┬──────────────────────────────────▲─────────────┘
                │ User Action                      │ ref.watch()
                ▼                                  │
  ┌───────────────────────────┐      ┌─────────────┴─────────────┐
  │   ChatQueueProcessor /    │      │      Riverpod Stores      │
  │   QueueManager (Offline)  │      │  (MessageList, ChatList)  │
  └─────────────┬─────────────┘      └─────────────▲─────────────┘
                │                                  │
                │ Save Mutation                    │ State Updates
                ▼                                  │
  ┌───────────────────────────┐      ┌─────────────┴─────────────┐
  │   SQLite Local Database   │─────►│    Typed EventBus Stream  │
  │ (AppDatabase Repositories)│ Reads│   (StreamController.bcast)│
  └───────────────────────────┘      └─────────────▲─────────────┘
                ▲                                  │
                │ Sync writes                      │ Socket / Sync Events
                └──────────────────┬───────────────┘
                                   │
                     ┌─────────────┴─────────────┐
                     │ SyncService & Socket.IO   │
                     └───────────────────────────┘
```

---

## What is Stored Locally?

The local SQLite database is organized to mirror the server's materialized state while providing additional structures for local queue management.

### 1. Identity & Social Graph

| Table         | Description                                                                                                        |
| :------------ | :----------------------------------------------------------------------------------------------------------------- |
| `user`        | Profiles for registered users including names, bios, pictures, birthday, region, color, and profile event counter. |
| `bot`         | Automated entities with descriptions and avatar references.                                                        |
| `handle_type` | Supported handle target types (`USER`, `CHAT`, `BOT`).                                                             |
| `handle`      | Globally unique identifier registry mapping handles to users, chats, or bots.                                      |
| `member`      | Relational mapping of user-to-chat membership, role assignments, and join timestamps.                              |
| `role`        | Granular permission sets, power levels, and color badges per chat.                                                 |

### 2. Conversations & Structure

| Table         | Description                                                                                |
| :------------ | :----------------------------------------------------------------------------------------- |
| `chat`        | Primary container for conversations (DM, Group, Channel, Forum) with delta event tracking. |
| `chat_type`   | Supported chat conversation modes (`DM`, `GROUP`, `CHANNEL`, `FORUM`).                     |
| `chat_sub`    | Sub-channels or topics within a chat room (threads/channels).                              |
| `pinned_chat` | User-specific persistent sorting and priority for the conversation list.                   |
| `chat_pin`    | Specific display position mapping for pinned chats.                                        |

### 3. The Messaging Engine

| Table              | Description                                                                                         |
| :----------------- | :-------------------------------------------------------------------------------------------------- |
| `message`          | Primary store for messages, system notifications, sub-channel references, and inline reply headers. |
| `edited_message`   | Registry of modified messages to track edit states.                                                 |
| `deleted_message`  | Soft-deletion registry to track message removals and synchronizations.                              |
| `reaction_message` | Stores emoji reactions and user associations per message.                                           |
| `pinned_message`   | Specific messages highlighted/pinned within a chat and sub-channel.                                 |
| `message_reply`    | Relational mapping for quote replies, threading, and text range selections.                         |
| `message_read`     | Read receipts tracking the highest read messages per user in a chat/sub-channel.                    |
| `favorite_message` | User-specific bookmarks for favorited messages across chats and sub-channels.                        |

### 4. Media & Assets

| Table           | Description                                                                                 |
| :-------------- | :------------------------------------------------------------------------------------------ |
| `file`          | Central metadata store for media (size, MIME type, waveforms, duration, local URI, S3 ref). |
| `message_files` | Many-to-many join table connecting files to specific messages.                              |

### 5. Persistence & Offline Queue

| Table             | Description                                                                                                       |
| :---------------- | :---------------------------------------------------------------------------------------------------------------- |
| `pending_message` | Legacy queue table for outgoing messages waiting for connectivity.                                                |
| `pending_file`    | Temporary registry for local file paths and active S3 upload states.                                              |
| `queue_job`       | Production offline-first execution queue supporting priority, retry backoff, progress, and payload serialization. |
| `local_settings` | Local-only settings and materialized copies of synchronized preferences, keyed by catalog setting key. |

> By storing this entire relational structure locally, Novyse can recover from crashes, survive network loss, and provide a desktop-class snappy experience.
