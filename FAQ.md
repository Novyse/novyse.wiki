# Frequently Asked Questions (FAQ)

> [!WARNING]
> **Work in Progress:** These questions and answers are currently temporary placeholders and mock/fake content. Please ignore them for now as the official FAQ list is being finalized.

Here are the most common questions and answers regarding Novyse architecture, security, and usage.

---

### Is Novyse really offline-first?

**Yes!** Novyse is built from the ground up so that you can create, edit, and manage your data without any internet connection. Everything is saved to a secure local SQLite database on your device and synchronized automatically as soon as you reconnect to the network.

---

### How is my data secured?

We utilize industry-standard cryptographic algorithms:

- **At Rest:** Local databases and persistent assets are protected with **AES-256** encryption.
- **In Transit:** All communication over the wire is secured with **TLS 1.3**.
- **Authentication:** We use zero-knowledge authentication mechanisms (OPAQUE protocol) so your plaintext credentials never touch the server.

Your privacy is our priority: only you control your keys and credentials.

---

### Can I self-host Novyse?

**Absolutely.** Novyse embraces decentralization and data ownership. We provide Docker images and configuration guides (BYOS — Bring Your Own Server) for S3 storage (MinIO, Garage, RustFS) and real-time voice (LiveKit) while maintaining the full feature set of the platform.

---

### Which platforms are supported?

Novyse is available across all major computing environments:

- **Desktop:** Native builds for Windows, macOS, and Linux.
- **Mobile:** Native applications for iOS and Android.
- **Web:** Full web application accessible at [app.novyse.com](https://app.novyse.com).

---

### Is there a limit to local data storage?

**No artificial limits.** The only constraint is the available physical storage on your device. Novyse is engineered to handle large datasets, chat histories, and media caches efficiently with minimal overhead and rapid queries via SQLite.
