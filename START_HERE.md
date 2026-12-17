# CSN.Live — start here

This zip holds the whole project, ready to build on a Mac.

## The three files to read first

| File | What it gives you |
| --- | --- |
| `AI_SESSION_NOTES.md` | The full record of the work so far: what is done, what is not, the logins, the commands, and the next steps. Read this before you ask anything again. |
| `csn_live/docs/RUN_ON_MAC.md` | How to install Xcode, Flutter and CocoaPods, and how to put the app on an iPhone. |
| `csn_live/docs/IOS_BUILD_HANDOFF.md` | How to make the Apple certificate, the profile and the four GitHub secrets. |

## The app in one line

A Flutter app for club owners: public club and event pages, staff sign-in, QR scan of a camera, live camera playback, and recording of the camera stream to the phone gallery. Data lives in Firebase project `csn-live-app`.

## Logins that work now

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@csnlive.app` | `Admin@CSN2026` |
| Red Table club | `redtable@csnlive.app` | `Club@CSN2026` |
| City Cues club | `citycues@csnlive.app` | `Club@CSN2026` |

Change these passwords before any store upload.

## Quick start on the Mac

```bash
git clone https://github.com/Navaneeth006/CSN_app.git
cd CSN_app/csn_live
flutter pub get
cd ios && pod install && cd ..
open ios/Runner.xcworkspace     # Runner > Signing & Capabilities > pick your Team
flutter run --dart-define-from-file=firebase_defines.json
```

Use `flutter run`, not the Xcode Run button. Xcode Run skips `firebase_defines.json`, so Firebase does not start and the logins fail.

## What is not done yet

- The iOS app **compiles without signing** on GitHub Actions (`iOS build check`, run 49996608885, 17 Dec 2026). No **signed** `.ipa` exists yet. That needs the Apple team.
- The app has **never run on a real iPhone or Android phone**. The UI, the delete actions and the recording flow are untested on a device.
- No store upload has happened. No upload key, no Apple team, no privacy policy URL.
- Crash reports (Crashlytics) are not added.

## Folder map

| Path | What it is |
| --- | --- |
| `csn_live/lib/` | The Dart code: UI, Firebase, camera, recording |
| `csn_live/ios/` | The iPhone project |
| `csn_live/android/` | The Android project |
| `csn_live/firebase/` | Firestore and Storage security rules |
| `csn_live/scripts/` | Account setup, source zip, store build helpers |
| `csn_live/docs/` | Run guide, signing guide, test plan, store checklist, privacy template |
| `.github/workflows/` | The two iOS build jobs |
| `dist/README.md` | The Android test build and the old notes |

The APK files are not in this zip. They are too big for email. They stay on the Windows PC in `dist/`.
