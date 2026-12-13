# CSN.Live — mobile application and release package

## Product goal

CSN.Live is a public directory and live-event app for clubs. People browse club pages and event posters without signing in. An Admin manages clubs and all events. Each Club account manages its own club profile and events. The app deliberately has no player profiles, player rankings, or score entry.

The camera workflow lets an authorized staff member scan a camera's QR label, open its RTSP feed, view an optional OBS browser overlay, and record the camera stream with that overlay composited into the saved video. The app also places the CSN.Live brand mark in the top-right of recordings when enabled.

## What is in this project

- A Flutter mobile project for Android and iOS.
- Dark CSN.Live public UI: Home, Events, Scan, Clubs, Recording Library; scanner is also in the top app bar and sign-in is at top-right.
- Public club search, club pages, event posters, YouTube links, and Live/Upcoming/Completed event views.
- Admin/Club forms for club profiles and event publishing.
- Event schedule mode: the start and end time automatically determine Upcoming, Live, or Completed on every device. Turn off automatic timing to choose a manual status. Schedule times are stored in UTC and displayed in the device's local time.
- Camera QR setup from sign-in and management: camera name, RTSP address, optional OBS overlay link, and overlay scale. Every saved recording gets the CSN.Live logo at the top-right. QR labels include connection details; keep them private.
- RTSP playback using LibVLC. Recording captures the camera stream directly, captures overlay page frames separately, composites the layers with FFmpeg, stops at 60 minutes, and saves the resulting video to the phone's app library and Photos/Gallery.
- Firebase Authentication role checks, Firestore real-time club/event reads and writes, and Firebase Storage image uploads. Firestore/Storage rules and the role-assignment helper are in this package.
- Local debug review mode with sample clubs/events when Firebase is not configured. Release mode does not accept demo credentials and does not seed the sample data.

## Current delivery status

This source and the attached Android ARM64 debug APK are review deliverables. They are **not yet an approved or signed store release**. The owner's Firebase project identifiers, Firebase account setup, Android upload key, Apple signing team, privacy/support details, and physical-device testing are still required. An iOS archive cannot be built on this Windows machine; finish that step on macOS with Xcode.

Do not upload the debug APK to Play Console. Use `scripts/build-play-store.ps1` after Firebase and signing are configured to build a signed Android App Bundle. For iOS, see `docs/STORE_RELEASE_CHECKLIST.md` and `FIREBASE_SETUP.md`.

## First review build

Install `artifacts/csn_live_arm64_review.apk` on a 64-bit ARM Android phone. It is a debug build and has the local review accounts:

- Admin: `admin@csn.live` / `admin123`
- Club: `club@csn.live` / `club123`

Review-mode edits are saved on that phone and do not sync. Configure Firebase before using real club/event information.

## Run the iOS app on a Mac

See `docs/RUN_ON_MAC.md`. It covers how to move the code to a Mac, install Xcode, Flutter and CocoaPods, set the signing team, and run the app on an iPhone with the Firebase values.

## File map

| Path | Purpose |
| --- | --- |
| `lib/main.dart` | App entry, RTSP player, scanner, camera recording, overlay capture/composition, and recording library |
| `lib/csn_live_app.dart` | Public club/event UI, role sign-in, event scheduling, club/editor screens, QR setup |
| `lib/camera_config.dart` | QR payload format and legacy RedWatch QR compatibility |
| `lib/csn_firebase_backend.dart` | Firebase startup, staff sign-in, live Firestore data, and image uploads |
| `lib/csn_firebase_options.dart` | Build-time Firebase client configuration; empty until the owner supplies project IDs |
| `firebase/` | Production Firestore and Storage access rules |
| `scripts/` | Android release build and one-time Firebase role assignment |
| `docs/` | Store checklist, listing draft, privacy-policy template, Mac/iPhone run guide, and iOS signing handoff |
| `THIRD_PARTY_NOTICES.md` | Media-library licenses and release-notice steps |
| `android/`, `ios/` | Platform code, permissions, recording support, and store identifiers |

## Build an Android review APK

```powershell
flutter pub get
flutter analyze --no-pub
flutter build apk --debug --split-per-abi --target-platform android-arm64
```

The current identifiers are `com.csnlive.app` for Android and iOS. Version is `1.0.0+1`. Confirm ownership and availability before publishing; changing an ID after store creation requires a new store app.

## Before calling the app store-ready

1. Complete the Firebase project setup in `FIREBASE_SETUP.md` and deploy the included locked-down rules.
2. Add production Admin/Club accounts and claims. Confirm one club cannot edit another club's records.
3. Create the Android upload key securely and configure ignored `android/key.properties`.
4. Complete the owner-reviewed privacy policy, support URL/contact, store listing, age rating, app access instructions, and Google Play Data safety declarations.
5. Build an Android `.aab` and iOS signed archive using owner credentials.
6. Test RTSP, scan, recording, overlay composition and resizing, watermark, gallery save, permission prompts, network loss, auto event timing, and manual event status on physical Android and iOS devices.
7. Check both stores' current submission requirements using the links in `docs/STORE_RELEASE_CHECKLIST.md` immediately before submission.

Background operation and RTSP/overlay behavior can vary by operating system and phone vendor. iOS can suspend apps in the background; do not promise uninterrupted iOS background recording until physical-device tests confirm the intended behavior.
