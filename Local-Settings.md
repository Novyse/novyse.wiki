# Client Settings Architecture

User settings in Novyse are divided between **synchronized preferences** replicated across the user's clients and **local configurations** stored strictly in the client device's SQLite database.

> ## Synchronization Model
>
> - **Synchronized (`[Synchronized]`)**: A changed preference generates a `SETTING_UPDATED` event in the existing `user_events` pipeline. Events are fetched with the existing `userEventID` used for all private user events and are broadcast to connected clients over Socket.IO. On reconnect, clients fetch missed events through the normal delta sync.
> - **Local Only (`[Local Only]`)**: Persisted strictly in the local SQLite `local_settings` table. These govern hardware-dependent configurations (e.g. microphone drivers, screen resolutions, audio DSP thresholds, local cache limits, and OS startup flags). Local values are never sent through settings sync.

---

## Complete Settings Taxonomy

```text
Settings Hierarchy
├── Account/
│   ├── Edit Profile/
│   │   ├── Display Name & Username ............ [Synchronized]
│   │   ├── Avatar & Profile Banner ............ [Synchronized]
│   │   ├── Bio & Custom Status ................ [Synchronized]
│   │   ├── Name Color in Chats ................ [Synchronized]
│   │   └── Linked Contacts .................... [Synchronized]
│   ├── Active Sessions ........................ [Synchronized]
│   ├── Log Out ................................ [Local Only]
│   └── Delete Profile ......................... [Synchronized]
│
├── Chat Settings/
│   ├── Media and Sounds/
│   │   ├── Pause music while recording ........ [Local Only] (switch)
│   │   ├── Pause music while playing media .... [Local Only] (switch)
│   │   ├── Autoplay GIFs & Videos ............. [Local Only] (switch)
│   │   └── Ear Speaker Mode ................... [Local Only] (switch)
│   └── Input & Formatting/
│       ├── Send message with Enter ............ [Local Only] (switch)
│       ├── Markdown & Code Block Toolbar ...... [Synchronized] (switch)
│       └── Smart Emoji & Sticker Suggestions .. [Synchronized] (switch)
│
├── Customization/
│   ├── Themes/
│   │   ├── Theme Selector ..................... [Synchronized]
│   │   ├── Create Custom Theme Studio ......... [Synchronized]
│   │   ├── Sync themes across all devices ..... [Synchronized] (switch)
│   │   └── Auto switch theme on holidays ...... [Synchronized] (switch)
│   └── Visual Assets/
│       ├── App Icons Selector ................. [Local Only]
│       ├── App Background Wallpaper ........... [Synchronized]
│       └── Message Density & Font Scale ....... [Local Only]
│
├── Storage/
│   ├── Local Storage/
│   │   ├── Storage Usage Graph ................ [Local Only]
│   │   ├── Clear All Cache .................... [Local Only]
│   │   ├── Auto-Remove Cached Media ........... [Local Only] (Retention Policy)
│   │   ├── Maximum Cache Size Limit ........... [Local Only] (LRU Cap)
│   │   └── Media Explorer & Bulk Cleaner ...... [Local Only]
│   ├── Cloud Storage (BYOS / S3)/
│   │   ├── Cloud Quota Graph .................. [Synchronized]
│   │   └── Purge Remote Cloud Media ........... [Synchronized]
│   ├── Automatic Media Download/
│   │   ├── When using Wi-Fi ................... [Local Only]
│   │   ├── When using Mobile Data ............. [Local Only]
│   │   └── When Roaming ....................... [Local Only]
│   ├── Save to Gallery ........................ [Local Only] (per chat type)
│   └── Reset Database & Resync ................ [Local Only]
│
├── Security & Privacy/
│   ├── Security/
│   │   ├── Password (OPAQUE Status & Change) .. [Synchronized]
│   │   ├── Multi-Factor Authentication (MFA) .. [Synchronized] (TOTP / FIDO2)
│   │   ├── Active Devices & Session Auditor ... [Synchronized]
│   │   ├── API Keys & Integrations ............ [Synchronized]
│   │   ├── Biometric App Lock ................. [Local Only] (switch)
│   │   └── Blocked Users List ................. [Synchronized]
│   └── Privacy/
│       └── Who Can See My Info/
│           ├── Last Seen & Online Status ...... [Synchronized]
│           ├── Profile Photo & Avatar ......... [Synchronized]
│           ├── Bio & About Details ............ [Synchronized]
│           ├── Birthday & Age ................. [Synchronized]
│           ├── Read Receipts & Typing Indicator [Synchronized] (switch)
│           ├── Forwarded Message Attribution .. [Synchronized] (switch)
│           └── Peer-to-Peer vs Relay Calling .. [Synchronized]
│
├── Notifications/
│   ├── Notifications for Chats/
│   │   ├── Private Chats ...................... [Synchronized] (switch)
│   │   ├── Groups ............................. [Synchronized] (switch)
│   │   ├── Channels ........................... [Synchronized] (switch)
│   │   └── Forums & Topic Threads ............. [Synchronized] (switch)
│   ├── Calls/
│   │   ├── Incoming Call Ringtone ............. [Local Only]
│   │   └── Call Vibration Pattern ............. [Local Only]
│   └── In-App Notifications/
│       ├── In-App Sounds ...................... [Local Only] (switch)
│       ├── In-App Vibrate ..................... [Local Only] (switch)
│       ├── In-App Preview (Pop on screen) ..... [Local Only] (switch)
│       ├── In-Chat Audio Effects .............. [Local Only] (switch)
│       └── Unread Badge Counter Rules ......... [Local Only]
│
├── Comms (Voice, Video & Screen Share)/
│   ├── Voice/
│   │   ├── Input Device & Gain Volume ......... [Local Only] (slider)
│   │   ├── Output Device & Master Volume ...... [Local Only] (slider)
│   │   ├── Interactive Mic Test (Loopback) .... [Local Only]
│   │   ├── Input Entry Mode (VAD / PTT) ....... [Local Only]
│   │   ├── AI Noise Suppression (RNNoise) ..... [Local Only] (switch)
│   │   ├── Audio Expander ..................... [Local Only] (switch)
│   │   ├── Noise Gate Cutoff Threshold ........ [Local Only] (slider)
│   │   ├── Typing & Keystroke Attenuation ..... [Local Only] (switch)
│   │   └── Acoustic Echo Cancellation (AEC) ... [Local Only] (switch)
│   ├── Video/
│   │   ├── Webcam Device Selector ............. [Local Only]
│   │   ├── Video Quality & Resolution ......... [Local Only] (720p/1080p/4K)
│   │   ├── Video Framerate (FPS) .............. [Local Only] (30/60 FPS)
│   │   └── Virtual Background & AI Blur ....... [Local Only]
│   ├── Screen Share/
│   │   ├── Screen Share Quality & Framerate ... [Local Only] (60 FPS Mode)
│   │   └── High-Fidelity Audio Passthrough .... [Local Only] (switch)
│   └── Comms Sounds/
│       └── Sound Effects Soundboard ........... [Local Only] (switches + volume)
│
├── System/
│   ├── General/
│   │   ├── Open on Startup .................... [Local Only] (switch)
│   │   ├── Open in Background (System Tray) ... [Local Only] (switch)
│   │   ├── Close Window to Tray ............... [Local Only] (switch)
│   │   └── GPU Hardware Acceleration .......... [Local Only] (switch)
│   └── Shortcuts/
│       ├── Keyboard Shortcut Manager .......... [Synchronized]
│       └── Global System-Wide Hotkeys ......... [Local Only]
│
├── Languages & Time/
│   ├── Application Language Pack .............. [Synchronized]
│   ├── Hour Format (12h vs 24h) ............... [Synchronized]
│   ├── First Day of the Week .................. [Synchronized]
│   └── Multilingual Spellcheck ................ [Local Only] (switch)
│
└── Info & Diagnostics/
    ├── Legal & Privacy/ ...................... [Local Only]
    │   ├── Privacy Policy ................... [Local Only]
    │   ├── Terms of Service ................. [Local Only]
    │   ├── App Licence (GPL-3.0-or-later) ... [Local Only]
    │   └── Open Source Licences ............. [Local Only]
    ├── Application Version & Build Hash ....... [Local Only]
    ├── Update Channel (Stable, Beta, Nightly) . [Local Only]
    ├── Check for Updates ...................... [Local Only]
    ├── Links (Docs, API, Roadmap, Status) ..... [Synchronized]
    └── Export Sanitized Diagnostic Logs ....... [Local Only]
```

---

## Navigation Index

- [1. Account](#1-account)
- [2. Chat Settings](#2-chat-settings)
- [3. Customization](#3-customization)
- [4. Storage](#4-storage)
- [5. Security & Privacy](#5-security--privacy)
- [6. Notifications](#6-notifications)
- [7. Comms (Voice, Video & Audio DSP)](#7-comms-voice-video--audio-dsp)
- [8. System & Desktop Integration](#8-system--desktop-integration)
- [9. Languages & Time](#9-languages--time)
- [10. Info & Diagnostics](#10-info--diagnostics)

---

## 1. Account

Governs personal cryptographic identity, public profile attributes, session lifecycles, and account termination.

| Setting                     | Control Type             | Scope          | Description                                                                                                           |
| :-------------------------- | :----------------------- | :------------- | :-------------------------------------------------------------------------------------------------------------------- |
| **Display Name & Username** | `Input`                  | `Synchronized` | Modifies the public display name and unique `@handle` tied to your identity.                                          |
| **Avatar & Profile Banner** | `Action`                 | `Synchronized` | Uploads cropped profile photos and full-width profile banners (supports animated WebP/GIF).                           |
| **Bio & Custom Status**     | `Input`                  | `Synchronized` | Custom biography text and ephemeral status emojis with optional countdown timers.                                     |
| **Name Color in Chats**     | `Color Picker`           | `Synchronized` | Customizes your username accent color and badge glow across group chats and channels for quick visual identification. |
| **Linked Contacts**         | `Action`                 | `Synchronized` | Manages verified email endpoints and optional recovery phone numbers.                                                 |
| **Active Sessions**         | `List / Action`          | `Synchronized` | Audits all logged-in devices with IP, geolocation, OS metadata, and instant remote revocation.                        |
| **Exit (Log Out)**          | `Action`                 | `Local Only`   | Clears authentication tokens and encryption session keys from the local device.                                       |
| **Delete Profile**          | `Action (Cryptographic)` | `Synchronized` | Permanently wipes identity keys, direct messaging channels, and associated cloud assets.                              |

---

## 2. Chat Settings

Controls in-conversation playback automations, media ducking, and keyboard dispatch workflows.

### Media and Sounds

| Setting                             | Control Type | Scope                 | Description                                                                                                                          |
| :---------------------------------- | :----------- | :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| **Pause music while recording**     | `Switch`     | `Local Only`          | Automatically pauses Spotify, Apple Music, or background desktop/mobile media players whenever voice or video note recording starts. |
| **Pause music while playing media** | `Switch`     | `Local Only`          | Temporarily pauses or ducks external media playback when listening to voice messages or video clips inside chat rooms.               |
| **Autoplay GIFs & Videos**          | `Switch`     | `Local Only`          | Toggles automatic looped playback for animated stickers, GIFs, and inline video attachments.                                         |
| **Ear Speaker Mode**                | `Switch`     | `Local Only (Mobile)` | Switches voice note playback from loudspeaker to internal phone earpiece when proximity sensor detects the device near your ear.     |

### Input & Formatting

| Setting                               | Control Type | Scope                  | Description                                                                                                        |
| :------------------------------------ | :----------- | :--------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **Send message with Enter**           | `Switch`     | `Local Only (Desktop)` | Dispatches messages on Enter (Shift+Enter for newline), or converts Enter to newline with a dedicated Send button. |
| **Markdown Toolbar**                  | `Switch`     | `Synchronized`         | Displays inline formatting tools for bold, italic, spoilers, and code syntax blocks.                               |
| **Smart Emoji & Sticker Suggestions** | `Switch`     | `Synchronized`         | Suggests auto-complete emojis when typing `:keyword` shortcodes.                                                   |

---

## 3. Customization

Controls application themes, seasonal effects, desktop launchers, and wallpaper backgrounds.

| Setting                                 | Control Type            | Scope          | Description                                                                                                               |
| :-------------------------------------- | :---------------------- | :------------- | :------------------------------------------------------------------------------------------------------------------------ |
| **Theme Selector**                      | `Select`                | `Synchronized` | Switches between built-in themes: _Dark Slate_, _Midnight OLED_, _Clean Light_, _Cyberpunk Neon_, _Forest_, and _Sunset_. |
| **Create Custom Theme**                 | `Action (Theme Studio)` | `Synchronized` | Theme editor to configure CSS tokens, background surface opacity, accent palettes, and border contrast.                   |
| **Sync themes across all devices**      | `Switch`                | `Synchronized` | Ensures consistent visual styles across web, desktop, and mobile clients.                                                 |
| **Auto switch theme based on holidays** | `Switch`                | `Synchronized` | Enables festive seasonal themes and subtle effects during Halloween, Winter Holidays, New Year, and Pride.                |
| **App Icons Selector**                  | `Select`                | `Local Only`   | Customizes application dock/taskbar icons (Classic, Minimalist, Dark Monochrome, Retro 3D, Gradient).                     |
| **App Background Wallpaper**            | `Action / Slider`       | `Synchronized` | Sets solid backgrounds, vector meshes, or custom images with adjustable blur and dimming filters.                         |
| **Message Density & Font Scale**        | `Slider`                | `Local Only`   | Adjusts UI font scale (80%–140%) and message bubble padding (Compact, Standard, Relaxed).                                 |

---

## 4. Storage

Manages disk space, local SQLite optimizations, retention policies, network bandwidth rules, and cloud quotas.

### Local Storage & Retention

| Setting                           | Control Type      | Scope        | Description                                                                                                                               |
| :-------------------------------- | :---------------- | :----------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Usage Breakdown Graph** | `Visualization`   | `Local Only` | Interactive disk space breakdown: Cached Images, Videos, Voice Notes, Documents, and SQLite DB.                                           |
| **Clear All Cache**               | `Action`          | `Local Only` | Clears all cached media files while preserving message history and cloud sync state.                                                      |
| **Auto-Remove Cached Media**      | `Select`          | `Local Only` | Automatically prunes cached media unused after a set retention period: _3 Days_, _1 Week_, _1 Month_, or _Keep Forever_ (Telegram-style). |
| **Maximum Cache Size Limit**      | `Slider / Select` | `Local Only` | Enforces a strict local storage cap (_1 GB_, _5 GB_, _16 GB_, _32 GB_, or _Unlimited_). Uses LRU (Least Recently Used) automatic pruning. |
| **Media Explorer & Bulk Cleaner** | `List / Action`   | `Local Only` | File browser to inspect local files sorted by size with multi-select deletion.                                                            |

### Cloud Storage (BYOS / S3)

| Setting                      | Control Type    | Scope          | Description                                                             |
| :--------------------------- | :-------------- | :------------- | :---------------------------------------------------------------------- |
| **Cloud Quota Graph**        | `Visualization` | `Synchronized` | Tracks storage consumed on your managed or self-hosted S3/MinIO bucket. |
| **Purge Remote Cloud Media** | `Action`        | `Synchronized` | Bulk deletes archived media assets from remote cloud buckets.           |

### Automatic Media Download & System Gallery

| Setting                           | Control Type   | Scope                 | Description                                                                                                        |
| :-------------------------------- | :------------- | :-------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **When using Wi-Fi**              | `Multi-Select` | `Local Only`          | Rules for automatic background downloads (Photos, Videos <50MB, Files <20MB).                                      |
| **When using Mobile Data**        | `Multi-Select` | `Local Only (Mobile)` | Restricts background media downloads on cellular connections.                                                      |
| **When Roaming**                  | `Multi-Select` | `Local Only (Mobile)` | Disables automatic downloads to prevent international roaming costs.                                               |
| **Save to Gallery / Camera Roll** | `Select`       | `Local Only`          | Auto-saves incoming media to the native OS photo library (_Disabled_, _Private Chats Only_, _Groups Only_, _All_). |
| **Reset Database & Resync**       | `Action`       | `Local Only`          | Rebuilds SQLite indices or wipes local tables to perform a clean resynchronization from cloud state.               |

---

## 5. Security & Privacy

Cryptographic credentials, two-factor authentication, developer keys, biometrics, and privacy visibility.

### Security

| Setting                               | Control Type    | Scope          | Description                                                                                                          |
| :------------------------------------ | :-------------- | :------------- | :------------------------------------------------------------------------------------------------------------------- |
| **Password (OPAQUE Protocol)**        | `Action`        | `Synchronized` | Manages zero-knowledge authentication status and changes master password without transmitting secrets to the server. |
| **Multi-Factor Authentication (MFA)** | `Action`        | `Synchronized` | Enforces two-step verification via TOTP Authenticator apps and FIDO2 / WebAuthn hardware security keys (YubiKey).    |
| **Active Devices & Sessions**         | `List / Action` | `Synchronized` | Live inspection of active client sessions with remote revoke capabilities.                                           |
| **API Keys & Integrations**           | `List / Action` | `Synchronized` | Generates, scopes, and revokes developer API tokens for bot integrations and CLI tools.                              |
| **Biometrics to Unlock**              | `Switch`        | `Local Only`   | Requires Face ID, Touch ID, or Windows Hello biometrics to unlock the application upon launch or after idle timeout. |
| **Blocked Users**                     | `List / Action` | `Synchronized` | Manages blocked users and restricted domains.                                                                        |

### Privacy & Visibility

| Setting                               | Control Type | Scope          | Description                                                                            |
| :------------------------------------ | :----------- | :------------- | :------------------------------------------------------------------------------------- |
| **Last Seen & Online Status**         | `Select`     | `Synchronized` | Granular visibility (_Everyone_, _My Contacts_, _Nobody_) with custom exception lists. |
| **Profile Photo & Avatar**            | `Select`     | `Synchronized` | Restricts avatar viewing to approved contacts.                                         |
| **Bio & About Details**               | `Select`     | `Synchronized` | Controls who can read your biographical profile.                                       |
| **Birthday & Age**                    | `Select`     | `Synchronized` | Visibility rules for date of birth and holiday celebration badges.                     |
| **Read Receipts & Typing Indicators** | `Switch`     | `Synchronized` | Transmits and displays double check marks and active typing indicators.                |
| **Forwarded Message Attribution**     | `Switch`     | `Synchronized` | Controls whether forwarded messages contain a clickable link back to your profile.     |
| **Peer-to-Peer vs Relay Calling**     | `Select`     | `Synchronized` | Uses direct P2P for ultra-low latency or Novyse Relay routing to hide your IP address. |

---

## 6. Notifications

Configures push delivery rules, call ringtones, vibration rhythms, and in-app sound effects.

### Chat & Channel Notifications

| Setting                    | Control Type      | Scope          | Description                                                                                      |
| :------------------------- | :---------------- | :------------- | :----------------------------------------------------------------------------------------------- |
| **Private Chats**          | `Switch`          | `Synchronized` | High-priority push alerts, badges, and sounds for one-on-one direct messages.                    |
| **Groups**                 | `Select / Switch` | `Synchronized` | Notifications for group conversations: _All Messages_, _Mentions Only (@you, @all)_, or _Muted_. |
| **Channels**               | `Switch`          | `Synchronized` | Silent push updates or alerts for subscribed public/private broadcast channels.                  |
| **Forums & Topic Threads** | `Select`          | `Synchronized` | Alerts only for subscribed topics or active participation threads.                               |

### Calls & In-App Alerts

| Setting                            | Control Type    | Scope                 | Description                                                                                       |
| :--------------------------------- | :-------------- | :-------------------- | :------------------------------------------------------------------------------------------------ |
| **Incoming Call Ringtone**         | `Select / File` | `Local Only`          | Choose built-in audio tones or upload custom ringtones.                                           |
| **Call Vibration Pattern**         | `Select`        | `Local Only (Mobile)` | Haptic motor dynamics (_Continuous_, _Heartbeat_, _Rapid Pulse_, _Silent_).                       |
| **In-App Sounds**                  | `Switch`        | `Local Only`          | Chimes played when receiving new messages while the app is active in foreground.                  |
| **In-App Vibrate**                 | `Switch`        | `Local Only (Mobile)` | Haptic feedback on message dispatch, reactions, and incoming alerts.                              |
| **In-App Preview (Pop on screen)** | `Switch`        | `Local Only`          | Floating toast banner with sender avatar, message snippet, and quick reply action.                |
| **In-Chat Audio Effects**          | `Switch`        | `Local Only`          | Mechanical click audio feedback when sending or receiving messages inside the active chat.        |
| **Unread Badge Counter Rules**     | `Select`        | `Local Only`          | Controls badge counters (_Count unread messages_ vs _Count unread chats_, _Exclude muted chats_). |

---

## 7. Comms (Voice, Video & Audio DSP)

Configures real-time communication drivers, hardware acceleration, 4K video feeds, and digital signal processing.

### Voice Engine & Audio Processing Suite

| Setting                              | Control Type      | Scope        | Description                                                                                                                  |
| :----------------------------------- | :---------------- | :----------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Input Device & Volume Slider**     | `Select / Slider` | `Local Only` | Selects microphone input driver and calibrates input gain (0% to 200% software pre-amp boost).                               |
| **Output Device & Volume Slider**    | `Select / Slider` | `Local Only` | Selects audio output device (speakers/headphones) and adjusts master playback volume.                                        |
| **Interactive Mic Test**             | `Action`          | `Local Only` | Real-time audio waveform visualizer with immediate loopback playback.                                                        |
| **Input Entry Mode**                 | `Select`          | `Local Only` | Toggles between **Voice Activity Detection (VAD)** with dynamic sensitivity or **Push-to-Talk (PTT)** with dedicated hotkey. |
| **AI Noise Suppression (RNNoise)**   | `Switch`          | `Local Only` | Deep neural network filter that removes fan noise, room chatter, and background traffic without degrading vocal quality.     |
| **Audio Expander**                   | `Switch`          | `Local Only` | Expands audio dynamic range, boosting quiet speech while preventing high-level clipping.                                     |
| **Noise Gate**                       | `Slider`          | `Local Only` | Sets a decibel cutoff threshold (e.g. `-42 dB`) to eliminate microphone transmission during breathing pauses.                |
| **Typing & Keystroke Attenuation**   | `Switch`          | `Local Only` | Acoustic notch filter that detects and suppresses mechanical keyboard clicks during voice calls.                             |
| **Acoustic Echo Cancellation (AEC)** | `Switch`          | `Local Only` | Prevents speaker feedback loop from re-entering the microphone.                                                              |

### Video, Webcam & Screen Sharing

| Setting                             | Control Type         | Scope                  | Description                                                                                          |
| :---------------------------------- | :------------------- | :--------------------- | :--------------------------------------------------------------------------------------------------- |
| **Webcam Device Selector**          | `Select`             | `Local Only`           | Chooses between built-in webcams, USB video capture devices, or OBS Virtual Cameras.                 |
| **Video Quality & Resolution**      | `Select`             | `Local Only`           | Target capture resolution: _720p HD_, _1080p Full HD_, or _4K Ultra HD_ with adaptive bitrate.       |
| **Video Framerate (FPS)**           | `Select`             | `Local Only`           | Video framerate capture: _30 FPS_ or _60 FPS_.                                                       |
| **Virtual Background & AI Blur**    | `Select`             | `Local Only`           | Applies real-time background blur (Light/Heavy), solid color backdrops, or custom image replacement. |
| **Screen Share Quality & FPS**      | `Select`             | `Local Only (Desktop)` | Broadcasts screens or application windows up to 4K at 60 FPS (Fluid Game Mode vs Text Clarity Mode). |
| **High-Fidelity Audio Passthrough** | `Switch`             | `Local Only (Desktop)` | Streams stereo system audio alongside screen broadcasts.                                             |
| **Comms Soundboard**                | `Switches / Sliders` | `Local Only`           | Sound effect toggles for room join, leave, mute, unmute, deafen, and screen share started.           |

---

## 8. System & Desktop Integration

Configures operating system startup, tray minimization, graphics acceleration, and keyboard hotkeys.

| Setting                              | Control Type      | Scope                  | Description                                                                                                                             |
| :----------------------------------- | :---------------- | :--------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Open on Startup**                  | `Switch`          | `Local Only (Desktop)` | Automatically launches Novyse on OS system boot.                                                                                        |
| **Open in Background (System Tray)** | `Switch`          | `Local Only (Desktop)` | Launches silently in the background tray/menu bar without displaying the main window.                                                   |
| **Close Window to Tray**             | `Switch`          | `Local Only (Desktop)` | Clicking `X` minimizes the application to the tray rather than terminating the process.                                                 |
| **GPU Hardware Acceleration**        | `Switch`          | `Local Only (Desktop)` | Enables GPU-accelerated graphics rendering for high-performance animations and reduced CPU usage.                                       |
| **Shortcut Manager**                 | `Hotkey Recorder` | `Synchronized`         | Configures keybindings across Navigation, Chat, Voice, and Window management.                                                           |
| **Global System-Wide Hotkeys**       | `Hotkey Recorder` | `Local Only (Desktop)` | Global hotkeys that operate even when Novyse is running in the background or during full-screen games (e.g. Global Mute, Push-to-Talk). |

---

## 9. Languages & Time

Localization, clock formatting, and regional calendar preferences.

| Setting                      | Control Type | Scope          | Description                                                                                                    |
| :--------------------------- | :----------- | :------------- | :------------------------------------------------------------------------------------------------------------- |
| **Application Language**     | `Select`     | `Synchronized` | Selects interface language pack (English, Italian, Spanish, French, German, Japanese, Chinese, +20 languages). |
| **Hour Format (12h vs 24h)** | `Select`     | `Synchronized` | Toggles between 24-hour military time (14:30) and 12-hour AM/PM format (2:30 PM).                              |
| **First Day of the Week**    | `Select`     | `Synchronized` | Sets Monday or Sunday as the start of the week for calendars and scheduling.                                   |
| **Multilingual Spellcheck**  | `Switch`     | `Local Only`   | Active multi-language spellchecking and grammar underlining in message input fields.                           |

---

## 10. Info & Diagnostics

Application runtime metadata, software updates, legal notices, community resources, and diagnostic bundles.

### Legal & Privacy

| Setting                  | Control Type             | Scope        | Description                                                                                                                                                |
| :----------------------- | :----------------------- | :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Privacy Policy**       | `Action (external link)` | `Local Only` | Opens https://www.novyse.com/legal/privacy-policy in the system browser.                                                                                   |
| **Terms of Service**     | `Action (external link)` | `Local Only` | Opens https://www.novyse.com/legal/terms-of-service in the system browser.                                                                                 |
| **App Licence**          | `Action`                 | `Local Only` | Shows the Novyse licence notice (full GPL-3.0 text taken verbatim from `LICENSE` in the [repo](https://github.com/novyse/novyse/blob/production/LICENSE)). |
| **Open Source Licences** | `Action`                 | `Local Only` | Flutter `LicensePage` showing the full licence text of every bundled library, taken verbatim from each package's own `LICENSE`.                            |

### Diagnostics

| Setting                         | Control Type | Scope          | Description                                                                                                                |
| :------------------------------ | :----------- | :------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **Novyse Version & Build Hash** | `Read-only`  | `Local Only`   | Displays the semantic version string, runtime version, and git commit hash.                                                |
| **Release Channel Selector**    | `Select`     | `Local Only`   | Switches between update branches: _Stable_, _Beta_, or _Nightly_.                                                          |
| **Check for Updates**           | `Action`     | `Local Only`   | Manually polls update servers for new client releases and security patches.                                                |
| **Official Links & Resources**  | `Navigation` | `Synchronized` | Quick access to Documentation, API Reference, Patchnotes, Public Roadmap, System Status, and GitHub.                       |
| **Export Diagnostic Logs**      | `Action`     | `Local Only`   | Generates a sanitized, zero-PII diagnostic archive containing connection logs, IPC traces, and system stats for debugging. |
