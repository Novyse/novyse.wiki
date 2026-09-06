# Novyse Auth SDK

The official standalone authentication SDK for integrating with the Novyse Auth Service. Currently, the SDK is actively available for **Flutter / Dart** (`novyse_auth`), with support for other runtimes planned.

---

## Key Features

- **Zero-Knowledge Authentication:** Implements the modern **OPAQUE** protocol (with native Rust-backed OPAQUE support for Mobile, Desktop, and Web via `flutter_opaque`), preventing the server from ever seeing or storing user plaintext passwords or unsalted hashes.
- **Session Lifecycle Management:** Automatic handling of JWT access tokens, long-lived refresh tokens, and API keys.
- **Platform-Specific Storage:**
  - **Mobile & Desktop:** Automatically persists `sessionId` using `FlutterSecureStorage`.
  - **Web:** Integrates with browser credentials (`withCredentials: true`) to maintain secure `HttpOnly` session cookies.
- **Lightweight & Modular:** Minimal dependencies, high-performance execution.

---

## Installation

### Flutter / Dart (Available)

Add the dependency to your `pubspec.yaml`:

```yaml
dependencies:
  novyse_auth: ^1.0.0
```

Or run via terminal:

```bash
flutter pub add novyse_auth
```

---

## Usage Example (Flutter)

```dart
final auth = NovyseAuth(NovyseAuthOptions(
  platform: Platform.mobile,   // Platform.mobile, Platform.desktop, Platform.web
  branch: Branch.development,  // Branch.production, Branch.preview, Branch.development
  baseUrl: Uri.parse('http://localhost:3000'), // optional
));

final result = await auth.apikey.list();
final jwt = await auth.token.get();
```

---

## Basic Workflow

The Novyse Auth SDK handles the cryptographic two-step registration and login handshake:

### 1. Registration

1. The client initiates the registration request with the chosen username.
2. The server returns a cryptographic challenge.
3. The client computes the OPAQUE record locally and finalizes registration.

### 2. Login

1. The client sends a login initiation request with the username.
2. The server responds with credential evaluation parameters.
3. The client calculates the session key and sends proof to the server.
4. Upon validation, the server issues access and refresh tokens.

---

## Related Links

- [Novyse Auth API Reference](API-Reference)
- [Libraries Overview](Libraries)
- [Interactive API Documentation (Scalar)](https://novyse.com/documentation/api)
