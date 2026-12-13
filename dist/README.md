# CSN.Live test build

## Files in this folder

| File | Size | Use |
| --- | --- | --- |
| `csn_live_firebase_test.apk` | 101 MB | Android test build **connected to Firebase** (`csn-live-app`, `arm64-v8a`) |
| `csn_live_arm64_fixed_review.apk` | 169 MB | Android test build (debug, sample data only) |
| `csn_live_ios_project.zip` | 675 KB | Full source to build the iOS app on a Mac |
| `csn_live_submission_package_fixed.zip` | 675 KB | Full source, docs and Firebase rules (no APK, no build folders) |

## Firebase test build

`csn_live_firebase_test.apk` talks to the real Firebase project `csn-live-app`. Install it the same way as the review build. It is a release build, so the old demo accounts (`admin@csn.live` / `admin123`) do **not** work.

These three accounts work now:

| Role | Email | Password |
| --- | --- | --- |
| Admin (all clubs) | `admin@csnlive.app` | `Admin@CSN2026` |
| Red Table Club | `redtable@csnlive.app` | `Club@CSN2026` |
| City Cues Club | `citycues@csnlive.app` | `Club@CSN2026` |

The list is also on the **Account access** screen. Two clubs and three events are already in Firestore, so the app has content on first open. Change the passwords before a store upload.

What the admin can do now: add, edit and delete clubs and events, upload a logo or poster, and create camera QR labels. Every save goes to Firebase, so all phones update by themselves. A club account sees only its own club and events.

Camera links may use RTSP, RTSPS, RTMP, RTMPS or HTTP/HTTPS (HLS). The record button records the camera stream, so it is not a screen capture.

To add a club email later:

```bash
node scripts/set-user-role.cjs you@example.com club red-table
```

The APK is signed with the Android debug key because no upload key exists yet. It installs on a phone but Play Console will reject it. See `csn_live/docs/STORE_RELEASE_CHECKLIST.md` for the store steps.

## Install on Android

Needs a 64-bit ARM phone (most phones since 2017) on Android 7.0 or newer.

1. Copy `csn_live_arm64_fixed_review.apk` to the phone (USB cable, Drive, or email to yourself).
2. Tap the file in the phone's Files/Downloads app.
3. Allow **Install unknown apps** for the app you opened it with, then tap **Install**.
   Play Protect may warn because the build is a debug build — choose **Install anyway**.
4. Open **CSN.Live**.

With a USB cable and developer tools you can also run:

```bash
# from the project root (the folder that contains dist/)
adb install dist/csn_live_arm64_fixed_review.apk
```

This is a review build. Do not upload it to Play Console; a store release needs a signed `.aab`.

## Review accounts

Open **Account access** (person icon on Home) → **Admin / Club sign in**:

- Admin: `admin@csn.live` / `admin123`
- Club: `club@csn.live` / `club123`

Without a Firebase project the app runs in review mode: sample clubs/events are shown,
edits stay on the phone, and sign-in only works in this debug build.

## What to check

- Public screens: Home, Events, Scan, Clubs, Library, event posters, YouTube links, status labels.
- **Account access → Admin / Club sign in → Set up a camera QR**, or **CSN.Live Admin /
  Club dashboard → Camera QR labels**: the new **CSN.Live logo on recordings** switch. Turn it off, generate the
  QR, scan it with the **Scan camera QR** icon on Home, and confirm the recording has no brand mark.
- **Overlay size** slider: the size chosen in the preview should match the saved video.
- Record a short clip, stop, and confirm it saves to the gallery (max 60 minutes).
- Watermark on: the logo sits in the top-right of the saved video.

Camera addresses, overlay links and live recording need a real camera on the same network.
Club logos and posters only upload once a Firebase project is configured.

## iOS (requires a Mac with Xcode)

An `.ipa` cannot be built on Windows — iOS apps must be compiled and signed by Xcode on macOS.
Step-by-step help for a Mac and an iPhone is in `csn_live/docs/RUN_ON_MAC.md`.
Use `csn_live_ios_project.zip`:

1. Copy the zip to a Mac, then extract it.
2. Install Xcode and CocoaPods, then in the extracted folder run:

   ```bash
   flutter pub get
   cd ios && pod install && cd ..
   ```

3. Open `ios/Runner.xcworkspace` in Xcode.
4. Select the **Runner** target → **Signing & Capabilities** → choose your Apple team.
   Change the bundle ID from `com.csnlive.app` if it is already taken.
5. Connect an iPhone, pick it as the run destination, and press **Run**.
6. For TestFlight, run `flutter build ipa --release` and upload the archive with Xcode.

The iOS project already allows plain `http://` OBS overlay pages inside the app's web view
(`NSAppTransportSecurity` → `NSAllowsArbitraryLoadsInWebContent`).

## Optional: build the signed .ipa with GitHub Actions

`.github/workflows/ios-ipa.yml` (at the project root, next to `csn_live/` and this `dist/`
folder) builds a signed `.ipa` on a macOS runner. Push this folder — the one that contains
`csn_live/` — to a GitHub repository first. The root
`.gitignore` keeps the APK and zips out of the push, because GitHub rejects files over 100 MB.

Add these repository secrets (Settings → Secrets and variables → Actions):

| Secret | Value |
| --- | --- |
| `IOS_CERTIFICATE_BASE64` | Base64 of your exported `.p12` signing certificate |
| `IOS_CERTIFICATE_PASSWORD` | The password you set when exporting the `.p12` |
| `IOS_PROVISIONING_PROFILE_BASE64` | Base64 of the `.mobileprovision` file |
| `APPLE_TEAM_ID` | Your 10-character Apple Developer team ID |

Create the two base64 values (PowerShell on Windows, Terminal on macOS):

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("cert.p12")) | Set-Clipboard
[Convert]::ToBase64String([IO.File]::ReadAllBytes("CSN_Live.mobileprovision")) | Set-Clipboard
```

```bash
base64 -i cert.p12 | pbcopy
base64 -i CSN_Live.mobileprovision | pbcopy
```

Then run **Actions → iOS signed IPA → Run workflow** and pick the export method:

- `app-store` — for TestFlight; use an App Store distribution profile.
- `ad-hoc` — installs straight onto iPhones whose UDIDs are in the profile.
- `development` — installs straight onto a development device.

The workflow stops with a clear error if the team or bundle ID (`com.csnlive.app`) in the
profile does not match. Download the `csn-live-signed-ipa` artifact, then install it with Xcode
(**Devices and Simulators**), Apple Configurator, or:

```bash
xcrun devicectl device install app --device <device-udid> csn_live.ipa
```

Upload a TestFlight build with **Transporter** or Xcode Organizer.

## Optional: connect Firebase

Production data, image uploads and real staff accounts need your own Firebase project.
Follow `FIREBASE_SETUP.md` in the source zip, then build with the `CSN_FB_*` dart defines.
