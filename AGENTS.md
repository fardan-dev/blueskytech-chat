# AGENTS.md

## Cursor Cloud specific instructions

### Platform requirement (important)

This repository is a native **iOS app** built with **Xcode + SwiftUI**, and it can only be
built, run, and tested on **macOS with Xcode**. Cursor Cloud agent VMs run on **Linux**, so
the application cannot be compiled or run in this environment.

Why it is macOS/Xcode-only:

- Source imports Apple-platform-only frameworks: `SwiftUI` and `UserNotifications`
  (these are closed-source and are **not** part of the open-source Swift toolchain for Linux).
- The app depends on `RealmSwift` (the Apple SDK) added as a Swift Package
  (`https://github.com/realm/realm-swift`).
- The project builds an iOS app bundle (`Blueskytech Chat.app`); the schemes and CI target an
  **iOS Simulator**.
- CI (`.github/workflows/development.yml`, `.github/workflows/production.yml`) runs on
  `runs-on: macos-latest` and uses `xcodebuild ... -destination "platform=iOS Simulator,..."`.

### How to build / run / test (macOS only)

These commands require macOS with Xcode 15.4 (Swift 5). They will NOT work on the Linux cloud VM.

- Open in Xcode: `open "Blueskytech Chat.xcodeproj"`, then Run (Cmd+R) on an iPhone simulator.
- Resolve the RealmSwift Swift Package dependency (Xcode does this automatically on first open).
- Build from CLI:
  `xcodebuild build -scheme "Blueskytech Chat" -project "Blueskytech Chat.xcodeproj" -destination "platform=iOS Simulator,name=iPhone 15"`
- Build for testing (mirrors CI):
  `xcodebuild build-for-testing -scheme "Blueskytech Chat" -project "Blueskytech Chat.xcodeproj" -destination "platform=iOS Simulator,name=iPhone 15"`

### Linux cloud VM notes

- There is no `swift`, `swiftc`, `xcodebuild`, or `xcrun` available, and Xcode cannot be
  installed on Linux. No update script can make this app buildable here.
- There are no package manifests to install (no `Package.swift`, `Podfile`, `package.json`,
  etc.); dependencies are managed by Xcode's Swift Package Manager integration inside the
  `.xcodeproj`. The startup update script is intentionally a no-op.
