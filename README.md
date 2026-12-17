# Photon Messenger — Swift / SwiftUI Framework

A Swift Package and Xcode iOS app that mirror the functionality, screens and interaction flows of the Android **PhotonMessenger** application, backed by the real Rust **rboson** Boson client library through a C-ABI/JSON FFI bridge. Everything outside the Boson client boundary uses native iOS/Apple frameworks (AVFoundation, Vision, UserNotifications, Photos, QuickLook, Keychain, CoreImage, SwiftUI localization).

The package is designed as a framework first:

- `BosonClient` — Swift API over the Rust `rboson` bridge (`RustDirectorGuest`, `RustDirectorClient`, `RustMessagingClient`), plus crypto/ID/key-backup/secret-stream wrappers and local Ion Store / profile-card registry fallbacks for components still empty upstream.
- `PhotonCore` — domain models, error model, identity/security vaults, profile isolation, session controller, notifications, QR helpers and Boson-wrapper services.
- `PhotonDesignSystem` — SwiftUI theme and shared components.
- `PhotonFeatures` — onboarding, chats, contacts, channels and settings ViewModels, repositories and SwiftUI screens.
- `PhotonApp` — application shell, dependency graph, navigation, accounts and session wiring.
- `PhotonMessengerDemo` — runnable SwiftUI demo executable backed by the real Rust bridge.

The package contains all **18 route-level user screens plus dialogs/overlays** found in the Android application, with the same ViewModel and repository functions, push navigation graph, bottom-tab rules, badging, snackbar behavior, dialogs and bilingual UI resources (`en` + `zh-Hans`).

---

## Requirements

- Swift 5.9+ (verified with Swift 6.4 / Xcode 27)
- macOS 14+ or iOS 17+
- Rust 1.92.0 and Xcode command-line tools only when rebuilding the checked-in `rust/BosonFFI.xcframework`; Swift builds need no network packages

## Open in Xcode and Run on iPhone Simulator

Open either:

```bash
open PhotonMessenger.xcworkspace
# or
open PhotonMessenger.xcodeproj
```

Then in Xcode:

1. Select the **PhotonMessenger** scheme in the toolbar.
2. Select an **iPhone Simulator** as the run destination, for example **iPhone 18 Pro** (iOS 17+).
3. Press **⌘R** (Run). Xcode builds the framework targets, installs the app in the simulator, and launches Photon.

The Xcode project has no external Swift package dependencies. It compiles the package sources as local static-library targets (`BosonClient`, `PhotonCore`, `PhotonDesignSystem`, `PhotonFeatures`, `PhotonApp`), links the Rust `rust/BosonFFI.xcframework` plus `libsqlite3`, `Security`, `SystemConfiguration` and `CoreFoundation`, and links them into the `PhotonMessenger` iOS application target. The Swift Package (`Package.swift`) exposes the same dependency graph for `swift build`, `swift test`, and the macOS demo executable.

Command-line simulator build:

```bash
xcodebuild \
  -project PhotonMessenger.xcodeproj \
  -scheme PhotonMessenger \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro' \
  build
```

## Build, Run and Test the Swift Package

From this directory:

```bash
swift build
swift test
swift run PhotonMessengerDemo
```

If SwiftPM reports a sandbox error in a restricted environment:

```bash
swift build --disable-sandbox
swift test --disable-sandbox
```

The demo executable uses the same real Rust-backed Boson client as the iOS app. Creating an identity or signing in requires a reachable Boson super-node URL (the default placeholder URL must be replaced in onboarding); the local model, key-backup, codec and profile-card-storage tests run fully offline.

---

## Architecture

```text
PhotonMessengerSwift/
├── Package.swift
├── PhotonMessenger.xcworkspace       # Open this in Xcode
├── PhotonMessenger.xcodeproj         # iOS app + local framework targets
├── App/
│   └── PhotonMessenger/              # iOS app entry point, Info.plist settings, assets, AppIcon, Localizable.xcstrings
├── Sources/
│   ├── BosonClient/              # Swift wrappers over the Rust rboson FFI + local fallbacks
│   ├── PhotonCore/               # AppError, display profiles, security, storage, session, notifications, QR
│   ├── PhotonDesignSystem/       # Adaptive Boson theme, avatars, badges, state views, snackbars, live QR scanner
│   ├── PhotonFeatures/
│   │   ├── Onboarding/           # AuthRepository, OnboardingViewModel, KeyBackupViewModel, views
│   │   ├── Chat/                 # ChatRepository, ChatViewModel, conversations, forward, media, voice, views
│   │   ├── Contacts/             # Contact/Channel repositories, view models, contacts/channel views
│   │   └── Settings/             # SettingsRepository, DevicePairingRepository, view models, settings/device views
│   ├── PhotonApp/                # AppContainer, AppViewModel, AppCoordinator, root navigation, accounts
│   └── PhotonMessengerDemo/      # @main macOS SwiftUI executable
├── rust/                         # Rust boson_ffi crate, vendored messaging overlay, XCFramework
└── Tests/
    ├── BosonClientTests/
    ├── PhotonCoreTests/
    └── PhotonFeaturesTests/
```

Dependency direction mirrors the Android project:

```text
BosonFFI (Rust staticlib)
        ▲
    BosonClient
        ▲
    PhotonCore ◄── PhotonDesignSystem
        ▲               ▲
        └──── PhotonFeatures
                    ▲
                PhotonApp
                    ▲
        PhotonMessengerDemo
```

---

## Complete UI Page Inventory

All Android routes and their functional equivalents are implemented.

### Shell / navigation
| Android concept | Swift implementation | Purpose |
|---|---|---|
| `PhotonNavHost` | `PhotonRootView` + `AppCoordinator` | Root gate (onboarding vs signed-in), profile relaunch on account change, tabs |
| `ConnectionBanner` | `ConnectionBannerView` | Connecting/securing/reconnecting/failed banner with Retry |
| Bottom navigation | `MainTabsView` | Chats / Contacts / Settings with unread and request badges |
| Home-node migration dialog | `Move your home super node?` alert | Confirm changing the configured Director node |
| `AccountsScreen` | `AccountsView` | Accounts list, switch/add/remove, and onboarding sign-in mode |

### Onboarding
`OnboardingView` implements all 14 Android steps:

1. **Welcome** — Create new identity / I already have an identity / existing-account shortcut
2. **NewIdentity** — generated ID and avatar
3. **BackupKey** — export key file, show QR, show numbered text grid, copy key, security warning
4. **CheckBackup** — verify two random key groups; show key again or remind later
5. **Server** — home-node URL, advanced Server ID pin (hidden until requested), live QR scan, Boson Identity shortcut
6. **ScanServer** — AVFoundation camera QR scanner (manual code fallback on Simulator)
7. **CreateProfile** — display name and bio
8. **Solving** — rboson Equihash proof-of-work registration solve progress
9. **ChooseWay** — Boson Identity on device / approve from another device / import backup
10. **Pairing** — pairing QR (CoreImage), waiting/expired/retry, in-app Boson Identity states
11. **ImportBackup** — system file importer, secure text entry, live QR scan
12. **ScanBackup** — AVFoundation camera QR scanner (manual code fallback on Simulator)
13. **Passphrase** — passphrase-gated device registration
14. **Authenticated** — session hand-off

`KeyBackupView` exposes the same backup and check flow from Settings.

### Chats
| Screen | Swift view | Functions |
|---|---|---|
| `ConversationsScreen` | `ConversationsView` | Search, unread badges, delivery indicators, delete conversation, New chat |
| `ChatScreen` | `ChatView` + `ChatViewModel` | Text/image/file/voice bubbles, invite cards, delivery receipts, retry, long-press menu, scroll-to-newest, auto-load older, real hold/slide-cancel/lock voice composer, Photos/Files attachment chooser |
| `ImageViewerDialog` | `ImageViewerSheet` inside `ChatView` | Full-screen, pinch zoom + pan, double-tap, drag-to-dismiss, tap chrome, Save / Share / Forward |
| `ForwardScreen` | `ForwardView` | Search, recent chats, contacts, forward text or attachment |

### Contacts & channels
| Screen | Swift view | Functions |
|---|---|---|
| `ContactsScreen` | `ContactsView` | Friends / Channels / Requests tabs, add friend, join ticket, create channel, row actions |
| `ContactDetailScreen` | `ContactDetailView` | Copy ID, bio, alias, mute, block, remove, Message |
| `CreateChannelScreen` | `CreateChannelView` | Name, notice, join permission, public announce |
| `ChannelDetailScreen` | `ChannelDetailView` | Roster, roles, promote/demote, ban/unban, kick, transfer ownership, rotate key, leave/delete, invite ticket |
| `InviteContactPickerScreen` | `InviteContactPickerView` | Search contacts and send named channel invite |
| `FriendRequestDialog` etc. | `FriendRequestSheet`, `AddFriendSheet`, `JoinChannelSheet`, `EditAliasSheet` | Request state actions, resend hello, block, remove |

### Settings & devices
| Screen | Swift view | Functions |
|---|---|---|
| `SettingsScreen` | `SettingsView` | Profile, public card, Boson ID/QR/7-tap identity key unlock, accounts/devices/sessions, theme, language, notifications, passphrase/recovery, about, sign out |
| `DevicesScreen` | `DevicesView` | Registered device list, remove with passphrase prompt, approve device, show device key |
| `SessionsScreen` | `SessionsView` | Online/offline sessions, revoke, optional device removal |
| `ApproveDeviceScreen` | `ApproveDeviceView` | Pairing code read, confirm/deny, passphrase gate, rescan |
| `ShowKeyScreen` | `ShowKeyView` | Warning → reveal → QR/text/copy device key |
| `ShowIdentityKeyScreen` | `ShowIdentityKeyView` | Same reveal flow for identity key |
| `KeyBackupScreen` | `KeyBackupView` | Backup and check from Settings |

---

## Functional Parity Matrix

| Domain | Implemented functionality |
|---|---|
| Identity | Real Ed25519 key generation, rboson proof-of-work registration, backup file/QR/text via `boson_crypto::key_backup`, backup challenge verification, key import, guest device pairing, Boson Identity request / server URL scanning, passphrase gate, device registration, node migration, 30-second sensitive clipboard clear |
| Accounts | Multiple isolated profiles, switch/add/sign in/remove, profile metadata/avatar/home node, hand-off and app relaunch simulation, sign-out preserving data |
| Messaging | Conversations, paged history, optimistic sending, retry, local delete, delivery receipts (`DELIVERED`, `EXPIRED`, unresolved/refused/internal failures), unread tracking, invite cards Join/Ignore |
| Attachments | System Photos/Files chooser, ImageIO compression to max 1600 px JPEG 80, 25 MB cap, inline vs Ion Store carrier selection, one-time XChaCha20-Poly1305 secret-stream encryption, retry upload reuse, download cache, Photos save / QuickLook open / system share sheet, full-screen image viewer |
| Voice | Real AVAudioRecorder/AVAudioPlayer, microphone permission flow, 60-second cap, live metering halo, hold/slide-cancel/lock gesture, blinking recording bar, duration metadata, inline/remote voice attachments |
| Contacts | Contacts feed, add by ID, send/accept/ignore/resend/remove/block requests, alias, mute, block, remove, profile enrichment |
| Channels | Create, join ticket, named invite, shareable ticket, leave/delete, transfer ownership, promote/demote, kick/ban/unban, rotate session key, channel details and roster |
| Settings | Profile edit with revision conflict handling, avatar update/remove, public card publish/update/unpublish, passphrase set/change/remove, recovery codes, portal URL, adaptive light/dark/system theme, in-app language (English/简体中文), notification authorization guidance, sign out |
| Devices | Device registry, removal with passphrase, pairing approval/denial, current device key reveal |
| Sessions | Live session list, online state, revoke, optional deregistration |
| Notifications | Real UNUserNotificationCenter local notifications, foreground suppression, preview suppression, message/friend-request notifiers, unread badge count, permission status refresh |
| QR | AVFoundation live camera scanning, Vision image decode, CoreImage QR generation, Boson code classification for super-node/pairing/user ID/private key/Boson Identity/other/unknown |

---

## Rust Boson Client Integration (`BosonClient`)

`Sources/BosonClient` is the only Boson client module linked by PhotonCore, PhotonFeatures and PhotonApp. It calls the Rust `rboson` client crates through the static `BosonFFI.xcframework` built from `rust/boson_ffi` (see `rust/README.md` for the build and C-ABI details).

### Crypto / identifiers (`Identifiers.swift`)

- `Base58` encode/decode
- `BosonId` (32-byte raw public key, Base58 / `did:boson` parsing via `rboson::Id`)
- `Signature.KeyPair`, `Signature.sign`, `Signature.verify` — real Ed25519 via `boson-crypto`
- `Random.secureBytes` — libsodium random via the bridge
- `KeyBackup.encode`, `parse`, `rows`, `gridLines`, `keyFileText`, `challenge`, `verify` — real `boson_crypto::key_backup`
- `SecretStream.seal/open` — libsodium XChaCha20-Poly1305 secret stream (`boson_crypto::secret_stream`)
- `Json.toBytes/fromBytes`

### Director client (`DirectorModels.swift`, `DirectorClient.swift`)

- Protocols `DirectorGuest` and `DirectorClient`
- Rust-backed implementations `RustDirectorGuest` and `RustDirectorClient`
- Models: `SuperNodeCode`, `PairingCode`, `RegistrationOptions`, `UserRegistration`, `ProfileUpdate`, `DirectorProfile`, `RecoveryMethods`, `NodeStatus`, `DeviceInfo`, `DeviceRegistration`, `RegistrationApproval`, `Avatar`, `AvatarRefresh`, `DirectorPublicProfile`
- Operations: node id, registration options, proof-of-work user registration (including initial device), device registration, guest pairing request/finish, pairing request read/approve/deny, profile read/update, passphrase set/update/clear, recovery codes, device list/remove, avatar get/change/remove/refresh, public profile/avatar lookup, node status
- Uses the same self-issued COSE/CWT authentication, hybrid TLS trust from `boson-http`, and Director REST contracts as `boson-director-client`/the Java Director

### Messaging client (`MessagingModels.swift`, `MessagingClient.swift`)

- Protocol `MessagingClient` with fluent `MessageBuilder`
- Listener protocols: `ConnectionListener`, `MessageListener`, `ContactListener`, `ChannelListener`, `FriendRequestListener`
- Models: `Contact`, `Channel`, `ChannelMember`, `Conversation`, `Message`, `FriendRequest`, `SessionInfo`, `MessageDeliveryReceipt`, `DeliveryStatus`, `ContentDisposition`, `ContentType`, `InviteTicket`
- `RustMessagingClient` owns a real `boson-messaging-client::Client` (SQLite persistence in `files/boson/messaging.db`, MQTT transport, contact sync, message encryption, channels, friend requests, sessions)
- Functions: start/stop, conversations, paged message history, send text/binary/headers/disposition, join channel, create invite ticket, create/update/leave/remove channel, contact CRUD, friend requests, block user, channel role/ban/unban/kick/transfer/rotate, sessions, revoke session
- Incoming client events are serialized by Rust to JSON and delivered to Swift through `boson_ffi_set_event_callback`

### Local fallbacks for upstream stubs

- **Ion Store** (`IonStore.swift`) — upstream `rboson/clients/ion-store` is empty, so `LocalFileIonStore` provides the app's `IonStore` surface with content-addressed local files encrypted by `boson_crypto::secret_stream`.
- **Profile cards** (`Higgs.swift`, `rust/boson_ffi/src/gateway.rs`) — upstream `rboson/clients/higgs` is empty, so the FFI implements the web gateway `/v1` transport directly: device-key CWT auth pinned to the gateway peer, real `boson-identifier` `BosonProfile` cards, signed DHT values, versioned publish and unpublish. This is what lets other super-nodes resolve a user's `homeNode` and `messagingHomePeer` for federated friend requests and messages. `LocalProfileCardRegistry` remains only as an offline/test fallback.
- **Delivery receipts** — `boson-messaging-client` currently has no public receipt listener callback; the UI therefore shows sent state without remote receipt updates.

---

## Repository & ViewModel Function Map

| Component | Public functions |
|---|---|
| `AppViewModel` | `confirmMigration`, `dismissMigration`, `profiles`, `accounts`, `activeProfileId`, `onSignedIn`, `reconcileProfileIdentityAndMaybeRelaunch`, `handOffToProfile`, `addAccount`, `switchProfile`, `signInToProfile`, `deleteProfile`, `onSignedOut`, `retryConnection` |
| `OnboardingViewModel` | all 39 Android functions: `chooseCreate`, `chooseExisting`, `continueToBackup`, `continueFromBackup`, `checkBackup`, `showKeyAgain`, `checkLater`, server input/scan/confirm, profile input, `createAccount`, `cancelSolving`, pairing/Boson Identity functions, import/scan backup, passphrase, `canGoBack`, `back` |
| `KeyBackupViewModel` | `continueFromBackup`, `check`, `showKeyAgain` |
| `ConversationsViewModel` | `onQueryChange`, `deleteConversation` |
| `ChatViewModel` | `loadOlder`, `send`, `retrySend`, `deleteMessage`, `joinInvite`, `ignoreInvite`, `sendAttachment`, `retryAttachment`, `download`, `startRecording`, `lockRecording`, `cancelRecording`, `stopAndSendRecording`, `retryVoice`, `toggleVoice`, `seekVoice`, `prepareForward`, `saveAttachment`, `openAttachment`, `shareAttachment` |
| `ForwardViewModel` | `onQueryChange`, `forward` |
| `ContactsViewModel` | `addFriend`, `openRequest`, `closeRequest`, `accept`, `ignore`, `resend`, `block`, `removeRequest`, `setMuted`, `setBlocked`, `setRemark`, `remove`, `joinChannel` |
| `ContactDetailViewModel` | `setMuted`, `setBlocked`, `setRemark`, `remove` |
| `CreateChannelViewModel` | `setName`, `setNotice`, `setPermission`, `setAnnounce`, `create` |
| `ChannelDetailViewModel` | `refresh`, `setRole`, `ban`, `unban`, `kick`, `leave`, `remove`, `transferOwnership`, `updateInfo`, `rotateSessionKey`, `invite` |
| `InviteContactPickerViewModel` | `onQueryChange`, `invite` |
| `SettingsViewModel` | `refreshBackupState`, `checkCard`, `publishCard`, `unpublishCard`, `refresh`, `saveProfile`, `setPassphrase`, `makeRecoveryCodes`, `dismissRecoveryCodes`, `openPortal`, `clearPassphrase`, `updateAvatar`, `removeAvatar`, `setThemeMode`, `setNotificationsEnabled`, `setNotificationPreview`, `signOut` |
| `DevicesViewModel` | `refresh`, `removeDevice`, `confirmRemoveWithPassphrase`, `dismissPassphrasePrompt` |
| `SessionsViewModel` | `refresh`, `revokeSession`, `confirmRemoveWithPassphrase`, `dismissPassphrasePrompt` |
| `ApproveDeviceViewModel` | `onScanned`, `approve`, `deny`, `rescan` |
| `ShowKeyViewModel` / `ShowIdentityKeyViewModel` | `deviceKeyBase58` / `userKeyBase58` |
| `AuthRepository` | `currentDirectorUrl`, `currentDirectorNodeId`, `setDirectorUrl`, `ensureDeviceKey`, `reachNode`, `powAvailable`, `newIdentity`, `pendingIdentityId`, `pendingIdentityKeyBase58`, `dropPendingIdentity`, `createAccountWithPow`, `signInWith`, `importBackup`, `startPairing`, `finishPairing`, `cancelPairing`, `isReady`, `hasUserKey`, `isPassphraseProtected`, `currentProfileName`, `registerDevice`, `ensureDeviceRegistered`, `checkNodeMigration`, `signOut` |
| `ChatRepository` | `conversations`, `header`, `messages`, `sendText`, `joinChannel`, `sendAttachment`, `sendVoice`, `discardSend`, `optimisticAttachment`, `downloadAttachment`, `localFile`, `loadOlder`, `removeConversation`, `removeMessage`, `forwardAttachment`, `forwardTargets` |
| `ContactRepository` | `contacts`, `friendRequests`, `contact`, `sendFriendRequest`, `acceptFriendRequest`, `removeFriendRequest`, `blockUser`, `setMuted`, `setBlocked`, `setRemark`, `removeContact` |
| `ChannelRepository` | `channels`, `channelDetail`, `fetchChannelDetail`, `createChannel`, `invite`, `inviteContact`, `joinChannel`, `leave`, `remove`, `setRole`, `ban`, `unban`, `kick`, `transferOwnership`, `updateInfo`, `rotateSessionKey` |
| `SettingsRepository` | `isBackupPending`, `themePreferences`, `notificationPreferences`, `keptProfile`, `loadProfile`, `updateProfile`, `updateAvatar`, `removeAvatar`, `cardState`, `publishCard`, `refreshCard`, `unpublishCard`, `setPassphrase`, `clearPassphrase`, `makeRecoveryCodes`, `portalUrl`, `loadSessions`, `loadDevices`, `revokeSession`, `removeDevice`, `setThemeMode`, `setNotificationsEnabled`, `setNotificationPreview`, `signOut` |
| `DevicePairingRepository` | `readRequest`, `approve`, `deny` |
| `SessionController` | `ensureConnected`, `onNetworkAvailable`, `retry`, `confirmMigration`, `dismissMigration`, `disconnect` |

---

## Storage, Security & Session Notes

- **Per-profile isolation**: each profile gets its own files root, secrets file, preferences file, avatar, cache, attachment cache, voice cache, local Ion Store, local profile-card registry and Rust messaging SQLite database. Switching profiles rebuilds `AppContainer`, equivalent to the Android app relaunch.
- **Identity vault**: atomic JSON record per profile, private keys sealed with AES-GCM through `KeySealer`.
- **Keychain sealing**: `KeystoreSealer` stores the device master key in Keychain with `WhenUnlockedThisDeviceOnly` accessibility (protected-file fallback only when Keychain is unavailable), seals identity material with AES-256-GCM, and excludes profile data from iCloud/iTunes backups. `SecretStore` values are AES-GCM sealed at rest with legacy plaintext migration.
- **AppError** unifies Director, Messaging, Ion Store and connection errors, including passphrase-required, rate-limit/backoff, session-limit and connection-rejected cases.
- **Display identity policy**: local alias/name > Director-resolved name > short ID, shared by contacts, chats, channels, requests and notifications.
- **Unread tracking**: per-conversation counts, active-conversation suppression and total badge count.
- **Profile cards**: publish, outdated detection, refresh and unpublish through the home node's Higgs web gateway (`/v1`) using real `boson-identifier` cards and signed DHT values. Cross-node messaging requires this card because the remote super-node verifies that the sender user is homed at the federating messaging peer.
- **Channel invite actions**: `FileChannelInviteStore` persists joined/ignored invitation decisions per profile, matching Android's Room-backed store.

---

## Android ↔ iOS Parity Notes

The interaction model, route graph and screen actions mirror the Android app:

- **Navigation**: one `NavigationStack` per bottom tab; bottom tabs are visible only on the top-level Chats / Contacts / Settings screens, and detail routes push with the tab bar hidden. Forward/contact/channel/create/invite route replacement matches Android `popUpTo` behavior.
- **Tabs and chrome**: unread/request badges, connection banner + Retry, migration dialog, account switcher/relaunch, sign-in picker, snackbars with auto-dismiss, long-press context menus, overflow menus and confirmations follow the Android flows.
- **Theme**: the Boson light/dark Material palette (`#0E7490` / `#4FD6C4`, cards, success/warning/error, background) is reproduced with adaptive SwiftUI colors and applied immediately from Settings.
- **Localization**: `Localizable.xcstrings` carries English plus Simplified Chinese translations mined from the Android `values-zh-rCN` resources; the Settings language choice relaunches the app and switches the SwiftUI locale.
- **Permissions**: camera, microphone, photo-library-add and notifications all use the native iOS permission prompts and Settings guidance.
- **Boson boundary**: the Director, Messaging, crypto/identifier and profile-card gateway stack is backed by the real Rust `rboson` crates through `BosonClient`; only the not-yet-implemented upstream Ion Store module is provided as a local fallback behind the same protocol.

### Intentional platform differences

1. **Real Boson networking with one local fallback** — Director, Messaging and profile-card publication use the real Rust `rboson` stack (HTTPS + hybrid TLS, CWT auth, MQTTS, real proof-of-work, SQLite persistence, Higgs web-gateway `/v1` DHT profile cards). Upstream `clients/ion-store` is still an empty stub, so attachment blobs above the inline threshold use `LocalFileIonStore`.
2. **Pairing** requires a second device (or another client) holding the account's user key to approve the pairing code; the new device's Rust bridge keeps the ephemeral pairing key and opens the sealed user key returned by the Director.
3. **Voice codec** — iOS has no native Opus/Ogg encoder; the real AVAudioRecorder records AAC in `.m4a` (`audio/mp4`) with the same duration metadata, bubble behavior, 60s cap and gestures. The attachment carrier contract is unchanged.
4. **Background delivery** — iOS has no Android-style ongoing foreground-service notification or indefinite background MQTT connection; the real messaging client reconnects while the app is active, and a production build should add iOS background modes. Notification authorization is still requested at launch like Android.
5. **Battery optimization card** — Android's `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS` guidance has no iOS equivalent, so only the notification-permission guidance card is shown.
6. **Screenshot protection** — iOS has no public FLAG_SECURE equivalent. Sensitive screens obscure themselves while the display is being captured, and the whole app is shielded in the app-switcher snapshot; still screenshots taken by the user while the app is active cannot be blocked by public iOS APIs. Private-key copies clear the clipboard after 30 seconds.
7. **Dialog presentation** — small Android AlertDialogs are presented as native iOS alerts where SwiftUI supports the content, or compact sheets where a secure field/passphrase form or an embedded QR-scan mode requires it. Actions, validation and state transitions are the same.
8. **Sharing / saving** — iOS uses `UIActivityViewController`, `QuickLook`, Photos add-only saving for images and the app Documents directory for files, in place of Android MediaStore/FileProvider.
9. **Free-form error text** — UI labels and cataloged messages are bilingual; dynamic error detail strings may fall back to English until a corresponding resource key is added.

## Tests

```bash
swift test
```

Current coverage (28 Swift tests plus 10 Rust bridge tests):

- **BosonClientTests (7)** — Rust-backed Ed25519 signing, key backup challenge/verification (including grid-display and case-sensitivity checks), secret-stream and local encrypted Ion Store round-trips, pairing/super-node codes, Rust messaging client creation.
- **Rust bridge tests (10, `cargo +1.92.0 test` in `rust/boson_ffi`)** — key pair/signature, key backup, secret stream, pairing code, short-lived CWT sign-in token freshness, Higgs profile-card build/value round-trip, gateway info + getPublished + publish HTTP flow, guest registration options + authenticated Director profile, guest pairing handoff with sealed user key, messaging client create/status/close.
- **PhotonCoreTests (10; includes file-backed channel-invite persistence and encrypted secret-store checks)** — display-profile precedence, scanned-code classification, session banner text, identity vault/key manager, profile lifecycle, unread tracker, theme/notification persistence, channel invite codec.
- **PhotonFeaturesTests (11; 4 live-node integration tests are skipped when no Boson Director/Messaging node is configured)** — attachment carrier/ref codec, local profile-card registry round-trip, passphrase-gated device removal, approve-device flow, key backup check, Contacts and Chats ViewModel local-list loading/refresh, plus the live onboarding/pairing/contacts/settings integration flows.

All offline tests pass.

---

## License

MIT — see `LICENSE`.
