# Novyse API Reference

Novyse provides modern HTTP and WebSocket APIs for authentication, real-time messaging, user management, and media streaming.

---

## Available Services

### 1. Auth Service
Handles identity, credential exchange (OPAQUE), multi-factor authentication, and token issuance.
- **OpenAPI Specification (JSON):**  
  [`https://auth.dev.novyse.com/docs/openapi.json`](https://auth.dev.novyse.com/docs/openapi.json)
- **Interactive UI:**  
  [Auth API Reference on novyse.com](https://novyse.com/documentation/api/auth)

---

### 2. API Gateway (Upcoming)
The central high-throughput gateway for real-time messaging, WebSocket channels, file attachments, and media relays.
- **Protocol:** HTTP/2 REST + WebSocket (Socket.io)
- **Core Endpoints:**
  - `GET /user/initialize`: Bootstrap client state upon connection (see [Data Synchronization](Data-Synchronization))
  - `POST /user/update`: Push and pull state changes and deltas
  - Real-time socket events for chat rooms, reactions, and presence.

---

## Authentication & Headers

Protected endpoints require the standard `Authorization` Bearer header:

```http
Authorization: Bearer <your_access_token>
Content-Type: application/json
```

For client libraries that automate this process, see [Libraries & SDKs](Libraries).
