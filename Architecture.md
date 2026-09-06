# Novyse Architecture & Core Concepts

Novyse is built with an uncompromising **Offline-First**, resilient, and privacy-preserving design philosophy. Instead of acting as a thin REST client that merely displays remote data, every Novyse client runs a local database engine, maintaining a local materialized state that synchronizes asynchronously with the backend.

---

## Architectural Philosophy

Traditional communication apps suffer from degraded responsiveness, loading spinners, and complete failures when network connectivity drops or flickers. Novyse solves this at the foundation:

1. **Single Source of Truth is Local:** All user interfaces are populated from the local SQLite database. Network fetches never directly render UI components.
2. **Instant Optimistic UI:** Incoming messages and user actions immediately update reactive **Riverpod** stores via a strongly typed **EventBus**, updating the UI at zero latency while writing to SQLite and queuing outgoing mutations.
3. **Resilient Synchronization:** Changes are propagated through an efficient **Ping & Fetch** delta mechanism over Socket.io and background push notifications (FCM / APNs).
4. **Strict Bitwise Security:** Role-Based Access Control (RBAC) is calculated on both client and server via high-performance bitwise **BigInt** operations and hierarchical power levels.

---

## Core Architecture Modules

Explore the dedicated technical documentation for each subsystem:

| Document                                                | Description                                                                                                | Key Technologies                          |
| :------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------- | :---------------------------------------- |
| **[Local Database & State Management](Local-Database)** | Technical overview of our local storage engine, materialized state, and table schemas.                     | SQLite, Riverpod, EventBus, Offline Queue |
| **[Data Synchronization](Data-Synchronization)**        | Comprehensive lifecycle of data updates, connection tokens, ping-and-fetch patterns, and real-time events. | Socket.io, JWT, FCM, REST deltas          |
| **[Client Settings Architecture](Local-Settings)**      | Granular taxonomy of user preferences, privacy configurations, and client sync flags.                      | Settings Engine, Bitmasks, Storage        |
| **[Permissions & RBAC](Permissions)**                   | Role-based access control, BigInt bitwise permissions, and hierarchical power levels.                      | BigInt, RBAC, Moderation, Security        |

---

## High-Level Data Flow Diagram

```text
  ┌─────────────────────────────────────────────────────────┐
  │                 Flutter UI (Widgets)                    │
  │     (ConsumerWidget / ConsumerStatefulWidget)          │
  └─────────────┬─────────────────────────────▲─────────────┘
                │ User Action                 │ ref.watch()
                ▼                             │
  ┌───────────────────────────┐ ┌─────────────┴─────────────┐
  │      Riverpod Stores      │ │   Local SQLite Database   │
  │  (MessageList, ChatList)  │ │ (AppDatabase Repositories)│
  └─────────────┬─────────────┘ └─────────────▲─────────────┘
                │                             │
                ▼                             │ Reads & Writes
  ┌───────────────────────────────────────────┴─────────────┐
  │                 EventBus & Sync Engine                  │
  │     (QueueProcessor, SyncService, GlobalEventBus)       │
  └─────────────────────────────┬───────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │ Dio REST              │ Socket.io             │ LiveKit WebRTC
        ▼                       ▼                       ▼
  ┌─────────────────────────────────────────────────────────┐
  │                   Novyse Cloud Services                 │
  │           (Auth, Gateway, Events, S3 Storage)           │
  └─────────────────────────────────────────────────────────┘
```
