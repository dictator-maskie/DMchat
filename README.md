# DMchat
DMchat is a private, WhatsApp-style encrypted chat app for Android. Connect via 14-digit IDs and friend requests with custom profile photos, private nicknames, and 100-member group chats using 15-digit IDs, @mentions, and approval modes. Send voice notes, images, &amp; 1 GB files with alerts, mute, block, biometric lock, and screenshot guard.
# DMchat

**DMchat** is a private, WhatsApp-style end-to-end encrypted messaging app for Android built with Kotlin, Jetpack Compose, Material 3, and Firebase. Connect using unique 14-digit user IDs—no phone number required—with encrypted 1:1 chats, group chats (GCs), media sharing, voice messages, large file transfers, notifications, and device-level security controls.

---

## Features

### Identity & Contacts
- **14-Digit Random User IDs:** Every account gets a unique 14-digit DMchat ID. Search users by ID and send friend requests before chatting.
- **Google Sign-In:** Authenticated via Jetpack Credential Manager and Firebase Auth.
- **Custom Profile Pictures:** Upload and update your profile photo anytime, visible across chat lists, conversations, and group chats.
- **Private Nicknames:** Assign custom nicknames to contacts that are visible only to you.
- **Remove & Restore Contacts:** Remove anyone from your chat list (hiding you from them as well), with restore support in Settings.

### Private 1:1 Messaging
- **End-to-End Encryption:** Messages and attachments are encrypted client-side with **AES-256-GCM**, with inspectable key fingerprints.
- **Saved Notes Vault:** A personal encrypted chat space for notes, photos, voice memos, and files.
- **Self-Destructing Timers:** Configure default and per-chat disappearing message timers.

### Group Chats (GCs)
- **15-Digit GC IDs:** Create group chats and join via unique 15-digit group IDs.
- **Up to 100 Members:** Supports groups with up to 100 participants.
- **Admin Controls:** Add or remove members, set a custom group display picture (GC DP), and toggle between **Auto Approval** and **Admin Approval** for join requests.
- **@Mentions:** Mention specific members directly inside group chats.

### Media & Large File Sharing
- **Voice Messages:** Record and play back encrypted voice notes inside conversations.
- **Image Sharing:** Send and view encrypted photos directly in chat using the Android Photo Picker.
- **Up to 1 GB File Transfers:** Stream large files up to **1 GB** using chunked AES-256-GCM encryption, with options to save or open files externally via `FileProvider`.

### Notifications, Mute & Block
- **System Notifications & In-App Alerts:** Dedicated Android notification channels for messages and friend requests, plus in-app heads-up banners and a built-in notification test tool.
- **Mute System:** Silence notifications for specific users or group chats and unmute anytime.
- **Block System:** Block unwanted users to stop communication immediately.

### Privacy, Security & Moderation
- **Biometric Vault Lock:** Lock DMchat with fingerprint, face unlock, or device PIN on launch or manually via **Lock Vault Now**.
- **Screenshot Blocking:** Toggle `FLAG_SECURE` to block screenshots, screen recordings, and app-switcher previews.
- **Network & Backup Hardening:** Enforces `usesCleartextTraffic="false"` and excludes sensitive keys and preferences from Android cloud backups.
- **Permanent Account Deletion:** Permanently delete your account with explicit `DELETE` confirmation.
- **Developer Moderation Console:** Designated developer accounts display a permanent red `[Dev]` badge and can manage user names/IDs, suspend or ban accounts, and join, control, or ban group chats.

---

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose & Material 3 (adaptive layouts with tablet split-pane support)
- **Architecture:** MVVM with `ViewModel`, Kotlin Coroutines, and `StateFlow`
- **Backend:** Firebase Authentication & Cloud Firestore (with Security Rules)
- **Encryption:** AES-256-GCM (`CryptoEngine`)
- **Preferences & Security:** DataStore Preferences, AndroidX Biometric, Credential Manager
- **Typography:** Inter & JetBrains Mono (bundled locally)

---

## Requirements & Permissions

- **Minimum Android Version:** Android 7.0 (`minSdk 24`)
- **Compile / Target SDK:** `37`
- **Runtime & Install-Time Permissions:**
  - `INTERNET` — Encrypted message and media sync
  - `USE_BIOMETRIC` — Vault lock authentication
  - `RECORD_AUDIO` — Voice note recording (microphone hardware marked optional)
  - `POST_NOTIFICATIONS` — Message and friend request alerts
  - Zero broad storage permissions (uses Android Photo Picker and SAF)

---

## Project Structure

```text
app/src/main/java/com/example/
├── auth/             # Google Sign-In via Credential Manager
├── crypto/           # AES-256-GCM encryption & key identities
├── data/
│   ├── model/        # Data models, message codec, constants
│   ├── preferences/  # DataStore vault & privacy preferences
│   └── repository/   # Firestore chat, GC, moderation & error handling
├── media/            # Avatar, voice note & chunked 1 GB file helpers
├── notifications/    # Notification channels & alert dispatcher
├── security/         # Biometric vault lock manager
└── ui/
    ├── components/   # Reusable avatars, media & friend-request UI
    ├── screens/      # Auth, Chats, 1:1, GC, Settings, Lock & Dev Console
    ├── theme/        # Material 3 colors, typography & shapes
    └── viewmodel/    # State management ViewModels
```

---

## Getting Started

1. Clone the repository and open it in **Android Studio**.
2. Create a Firebase project with **Authentication (Google Sign-In)** and **Cloud Firestore** enabled.
3. Add your `google-services.json` file to the `app/` directory.
4. Deploy the included `firestore.rules` to your Firestore database.
5. Sync Gradle and run the app on a device or emulator running Android 7.0+.

> **Note:** Debug builds are signed with a default debug key, which Android/Play Protect may warn about when sideloaded. For public distribution, build a signed release APK or AAB using your own private upload keystore.
