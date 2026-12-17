# CSN.Live — full session record

Hand this file to any new AI session. It is the written record of everything done on this project, so no one has to explain it again.

Last update: 17 December 2026.

---

## 1. What the owner asked for

1. Connect the Flutter app to Firebase, with default logins: one Admin and two club accounts, plus their details.
2. Improve the app, the workflow and the UI. Use friendly words. Make it run smoothly.
3. After a QR scan, the record button must record the camera video, not a screen capture. Support all the camera protocols.
4. Make the app pass Google Play and App Store review rules.
5. Build the iOS app with GitHub Actions and make it work fully.

## 2. What is true right now

| Item | State |
| --- | --- |
| Firebase project `csn-live-app` | Connected. Auth, Firestore, Storage on. Blaze plan on. |
| Default logins | Created, claims set, verified by REST sign-in. |
| Seed data | 2 clubs, 3 events in Firestore. |
| Android release APK | Built, signed with the Android debug key, copied to `dist/csn_live_firebase_test.apk` (about 96 MB). |
| `flutter analyze` | No issues. |
| iOS compile | **Passes.** GitHub `iOS build check` run 49996608885 (17 Dec 2026) built the app without signing. No signed `.ipa` yet: needs the Apple team. |
| Real device test | **Never run.** No phone has installed the app. |
| Git | Pushed to `https://github.com/Navaneeth006/CSN_app.git`, branch `main`. |
| Store upload | **Not done.** Needs owner accounts, upload key, privacy policy URL. |

## 3. Credentials and identifiers

Default logins (real Firebase Auth users, not a demo mode):

| Role | Email | Password | Claim |
| --- | --- | --- | --- |
| Admin | `admin@csnlive.app` | `Admin@CSN2026` | `admin: true` |
| Red Table | `redtable@csnlive.app` | `Club@CSN2026` | `clubId: red-table` |
| City Cues | `citycues@csnlive.app` | `Club@CSN2026` | `clubId: city-cues` |

Firebase project `csn-live-app`:

- Android API key `AIzaSyBpcMsOgjt2DkvlTbXJrIOyjvirE4yXZtE`
- iOS API key `AIzaSyCdmMdnKYZuJ5myHYH2JlYm7ePFaUdOTV4`
- Sender ID `1022826541764`
- Storage bucket `csn-live-app.firebasestorage.app`
- Android app ID `1:1022826541764:android:089c9b3f5544d823af4f91`
- iOS app ID `1:1022826541764:ios:4dbb3406192768fcaf4f91`

All of these are in `csn_live/firebase_defines.json`. They are client values, not secrets. Never commit a service-account key, a `.jks`, a `.p12`, a `.mobileprovision` or a password file.

Firebase CLI login used: `2211navi2211@gmail.com`. Token at `C:\Users\2211n\.config\configstore\firebase-tools.json` on the Windows PC.

## 4. What was done, in order

### 4.1 Firebase

1. Created project `csn-live-app`, turned on Email/Password sign-in, and turned on the Blaze plan, because Cloud Storage needs it.
2. Deployed the Firestore and Storage rules from `csn_live/firebase/`.
3. Wrote `csn_live/scripts/provision-defaults.cjs`. It creates or reuses the three users, sets the custom claims, and seeds 2 clubs and 3 events. It is safe to run again.
4. Ran it. The CLI OAuth token was used with the REST API, so no service-account key file was ever created.
5. Checked the result with REST sign-in: each account returned the correct claim. Firestore holds clubs `city-cues`, `red-table` and events `city-cues-open-cup`, `red-table-friday-league`, `red-table-sunday-stream`.
6. `csn_live/scripts/set-user-role.cjs` adds a real club email later: `node scripts/set-user-role.cjs you@example.com club red-table`.

### 4.2 App and UI

- `lib/csn_live_app.dart`: added the default-login card on the Account screen, password show/hide, friendly sign-in errors (`friendlySignInError`), save and delete confirm dialogs with snackbars, delete for clubs and events, pull-to-refresh (`store.refresh`), empty states, and a cache (`_cache`).
- `lib/csn_firebase_backend.dart`: added `deleteClub` and `deleteEvent`.
- `lib/camera_config.dart`: exports `streamSchemes` and `isStreamAddress`, and reads wider QR codes.
- `lib/main.dart`: uses the shared protocol check, new wording ("Camera stream link", "Record video").
- Protocols now accepted: RTSP, RTSPS, RTMP, RTMPS, HTTP/HTTPS (HLS `.m3u8`).
- The record button records the camera stream plus the overlay with FFmpeg, not the screen. It stops at 60 minutes and saves to the gallery. The CSN.Live logo is optional.

### 4.3 iOS build work

- `.github/workflows/ios-ipa.yml`: signed build, needs the four Apple secrets, runner `macos-15`, passes `--dart-define-from-file=firebase_defines.json`.
- `.github/workflows/ios-build-check.yml`: unsigned compile check, needs no secrets, runs on push to `csn_live/ios/**`, `csn_live/lib/**`, `csn_live/pubspec.yaml`, `csn_live/firebase_defines.json`, or by hand.
- `csn_live/ios/Podfile` pins `MobileVLCKit 3.7.5`, iOS 15.0 minimum.
- `csn_live/ios/Runner/Info.plist` has the camera, photo library and local network permission texts, plus the http-in-webview exception for OBS overlays.
- There is **no** `GoogleService-Info.plist`. It is not needed: `lib/csn_firebase_options.dart` builds the options from the dart defines.

### 4.4 iOS compile check: the three fixes (17 Dec 2026)

Earlier runs failed. I ran the check through the GitHub API and read the logs. Three real bugs were fixed:

1. `ios/Flutter/Debug.xcconfig` and `Release.xcconfig` did not include `Pods-Runner.debug.xcconfig` / `Pods-Runner.release.xcconfig`. Without them the MobileVLCKit pod is not linked. Fixed.
2. `ios/Runner/AppDelegate.swift`: `pluginRegistry.registrar(forPlugin:)` returns an optional in Flutter 3.44. Added `guard let registrar = ... else { return }`.
3. Commits: `4ca2b37` (xcconfig) and `4e2f9bb` (AppDelegate). The push of `4e2f9bb` ran the check: **success**, job 154112702670, 17 Dec 2026 07:08 UTC.

To read a failing run log: use the GitHub app tools, `GITHUB_DOWNLOAD_WORKFLOW_RUN_LOGS` gives a signed zip link; fetch it with `curl` in the terminal, unzip, and read `Compile iOS without signing/6_Build the app without signing.txt`. The job log preview cuts the start, not the error at the end.

Note: the build prints a warning that the plugins are Swift Packages while the project still uses CocoaPods. That is expected here. The Podfile is kept for MobileVLCKit. The build works.

### 4.5 Docs written

- `csn_live/docs/RUN_ON_MAC.md` — Mac and iPhone run guide.
- `csn_live/docs/IOS_BUILD_HANDOFF.md` — Apple certificate, profile and GitHub secrets, click by click.
- `csn_live/docs/DEVICE_TEST_PLAN.md` — the tests to run on a phone.
- `csn_live/docs/STORE_RELEASE_CHECKLIST.md` — store steps, errors, load facts.
- `csn_live/docs/STORE_LISTING_DRAFT.md`, `csn_live/docs/PRIVACY_POLICY_TEMPLATE.md`.
- `csn_live/scripts/package-source.ps1` — makes both source zips without build folders.

### 4.6 Git

The project folder used to sit inside the unrelated repository `FSD_LAB_10`, whose root was the Windows user folder. It now has its own repository:

- Remote: `https://github.com/Navaneeth006/CSN_app.git`
- Branch: `main`
- Folder: `C:\Users\2211n\Desktop\firebase`
- Pushed commits: `bb4626b` (the app), `94a4d2f` (Mac guide), `d1ab185` (signing handoff).
- `*.apk`, `*.aab` and `*.zip` are git-ignored, because GitHub rejects files over 100 MB.

## 5. Commands that work (Windows PC)

```bash
cd "C:/Users/2211n/Desktop/firebase/csn_live"
flutter analyze --no-pub
flutter build apk --release --split-per-abi --target-platform android-arm64 --dart-define-from-file=firebase_defines.json
```

Output: `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk`. Flutter 3.44.2, Gradle warm build about 2 minutes.

Regenerate the source zips (PowerShell, about 1 minute):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File csn_live/scripts/package-source.ps1
```

Notes learned the hard way:

- `zip` is not installed in Git Bash. `Compress-Archive` over the whole folder times out. The script uses `robocopy` to a temp stage first.
- Terminal is Git Bash on Windows. Use POSIX paths with forward slashes.

## 6. What is blocked, and on what

| Blocked item | Needs |
| --- | --- |
| iOS build | A paid Apple Developer account and either a Mac or the four GitHub secrets. A free Apple ID works only for a 7-day install made on a Mac. |
| TestFlight | Paid Apple Developer Program, App Store Connect app record. |
| Play Store upload | Play Developer account, an upload keystore, signed `.aab`. |
| App Store / Play listing | Filled privacy policy on a public URL, support contact, screenshots. |
| Club emails | The client's real club addresses. |

## 7. Decisions made, and why

- **Real users instead of a demo mode.** The old demo logins (`admin@csn.live` / `admin123`) only worked in a debug build. The three new accounts are real Firebase users with claims, so they work in release builds too.
- **Claims, not a database role field.** Firestore rules read `request.auth.token.admin` and `request.auth.token.clubId`, so a club cannot edit another club's data.
- **The CLI token instead of a service-account key.** Nothing secret had to be stored on disk.
- **Two iOS workflows.** The signed one needs Apple secrets. The check one needs nothing, so a compile break is caught early.
- **Passwords shown in the app for now**, on the Account screen, with a "change before launch" warning. Remove that card before the store upload.

## 8. Next steps, in order

1. Read `START_HERE.md` and `csn_live/docs/RUN_ON_MAC.md`.
2. The unsigned **iOS build check** already passes (17 Dec 2026). No need to run it again unless the code changes.
3. On the Mac: install Xcode, Flutter, CocoaPods, clone the repo.
4. Set the signing team in Xcode, then `flutter run --dart-define-from-file=firebase_defines.json` on an iPhone. Firebase is already connected through `firebase_defines.json`; no other Firebase step is needed.
5. Run the tests in `csn_live/docs/DEVICE_TEST_PLAN.md`. Send me every failure.
6. Change the three default passwords, and remove the password card from the Account screen.
7. Join the Apple Developer Program (and Google Play), then follow `IOS_BUILD_HANDOFF.md` and `STORE_RELEASE_CHECKLIST.md`.

## 9. Working on the Mac with Freebuff

A new chat has no memory of the old chat. Give it the folder and say: "Read `START_HERE.md` and `AI_SESSION_NOTES.md`, then continue." The two files carry the whole state.

What that session can do by itself:

- Clone the repo, run `flutter pub get`, `pod install`, `flutter analyze`, and both builds.
- Set the signing team and bundle ID in the Xcode project files.
- Read and fix Dart errors, and edit the docs.
- Build an unsigned iOS app, and run the app on a connected iPhone with a free Apple ID, once the signing is in place.

What it needs from the person, because it is a person's secret or a physical act:

- The Apple ID password and the two-factor code, typed into Xcode. Never send these in chat.
- The Mac login password for the Keychain prompt, and "Always Allow" on the codesign prompt.
- The iPhone connected, unlocked, trusted, with Developer Mode on.
- The camera on the same Wi-Fi, and its stream link.
- Its own eyes: the AI cannot see the phone screen. It reads Terminal text only.

What it cannot do:

- Sign for TestFlight or the App Store without the paid Apple Developer Program and the team certificate.
- Approve the Xcode licence, download Xcode, or click GUI dialogs for you at the first start.
- Push to GitHub without a login on that Mac.
- Test the camera, the QR scan or the recording. A simulator has no camera.

Expected first run on a new Mac: Xcode download 40 GB and one to three hours. `pod install` may take ten minutes the first time, because it downloads the video library. The first `flutter run` on the iPhone takes about five to fifteen minutes.

## 10. Do not do

- Do not commit or send a `.jks`, `.p12`, `.mobileprovision`, service-account JSON, or any password.
- Do not upload the debug-signed APK to Play Console. It will be rejected.
- Do not use the Xcode Run button for testing Firebase. Use `flutter run` with the dart defines.
- Do not promise iOS background recording. iOS suspends apps; test it on a real phone first.
- Do not test the camera or QR in the Mac simulator. It has no camera.
- Do not save the Apple ID password on a friend's Mac. Sign out of Xcode when you finish.
