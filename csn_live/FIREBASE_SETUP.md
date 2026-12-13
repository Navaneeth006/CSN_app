# Connect the CSN.Live Firebase backend

The app is wired for Firebase Authentication, Cloud Firestore live updates, and Cloud Storage for club logos and event posters. It is intentionally not connected to a real project yet: no Firebase project ID or owner credentials were supplied. Until configured, debug builds use the on-device review sample. A release build with no Firebase configuration has no demo sign-in.

## Connection status

The owner's Firebase project now exists: project ID `csn-live-app` (display name "CSN Live"). These parts are done:

- Android app `com.csnlive.app` and iOS app `com.csnlive.app` are registered.
- `.firebaserc` points at `csn-live-app`, so the CLI commands below work from this folder.
- `firebase_defines.json` holds the client identifiers for `--dart-define-from-file`.
- The Firestore, Storage and Identity Toolkit APIs are enabled.
- Billing is on (the Blaze plan) for `csn-live-app` only. The RoadX project is not billed and is not touched.
- Email/Password sign-in is on. Google sign-in is not used by the app code.
- The Firestore and Storage rules are deployed. They replaced the open rules that Firestore test mode writes.
- `scripts/enable-apis.cjs`, `scripts/initialize-auth.cjs`, `scripts/auth-status.cjs` and `scripts/billing-status.cjs` are the helpers used to do these steps with the CLI login. They are read-only except for the API and Auth settings.

**Do not leave Firestore in test mode.** Test mode allows every read and write to anyone who has the project ID, and it stops after about 30 days. The rules in `firebase/firestore.rules` are already deployed, so writes now need an Admin or Club account. Run `firebase deploy --only firestore:rules,storage` again after you change them.

### Move to the client's project later

1. Ask the client to make their own Firebase project and add you as an Owner under Project settings > Users and permissions.
2. Switch the CLI: `firebase use --add`, then pick the new project.
3. Run `node scripts/enable-apis.cjs`, `node scripts/initialize-auth.cjs` and `firebase deploy --only firestore:rules,storage` with `PROJECT` in those scripts changed to the new project ID.
4. Register `com.csnlive.app` for Android and iOS in the new project, then write the new client values into `firebase_defines.json`.
5. Move the data with `firebase firestore:export` on the old project and `firebase firestore:import` on the new one, or retype the few records.
6. Rebuild the APK with `--dart-define-from-file=firebase_defines.json`. The old APK stays bound to the old project.

Google sign-in on Android also needs the signing SHA-1 in the new project. The debug APK in `dist/` has SHA-1 `79456133695d141155157e095bdfe9a97823169e`; the release key will have a different one.

## Default logins (already created)

`node scripts/provision-defaults.cjs` creates the three starter accounts, sets their roles, and writes two clubs with three events. It runs with the Firebase CLI login, and it writes no key file. These accounts work now:

| Role | Email | Password |
| --- | --- | --- |
| Admin (all clubs) | `admin@csnlive.app` | `Admin@CSN2026` |
| Red Table Club | `redtable@csnlive.app` | `Club@CSN2026` |
| City Cues Club | `citycues@csnlive.app` | `Club@CSN2026` |

The app shows the same list on the Account screen. **Change all three passwords before you send the app to a store.** In Firebase Console > Authentication, open each user and use Reset password, or create the real client accounts and delete these.

To later give a club its own email:

1. Add the user in Firebase Console > Authentication.
2. Run `node scripts/set-user-role.cjs newclub@example.com club red-table`. The club ID must match a document in `clubs`.
3. Ask the club to sign out and sign in again so the new role claim applies.

## 1. Create the Firebase project

In Firebase Console, create or select the owner's project. Register these app IDs:

- Android: `com.csnlive.app`
- iOS: `com.csnlive.app`

Enable Email/Password under Authentication. Create Cloud Firestore and Cloud Storage in the project. Keep the service account private. Never add a service-account JSON, signing key, or passwords to this project zip or source control.

**Billing:** Current Firebase instructions require Cloud Storage projects to be on the Blaze pay-as-you-go plan. Storage, download, and network costs depend on actual use and region; set budget alerts and review quotas before launch. Firebase pricing can change, so the owner should check the current pricing page before enabling uploads.

## 2. Deploy database and image rules

From this folder, copy `.firebaserc.example` to `.firebaserc`, replace its example project ID, install the Firebase CLI, log in as a project administrator, then run:

```powershell
firebase use --add
firebase deploy --only firestore:rules,storage
```

The rules allow public reading of club/event pages. Only an Admin or the matching Club account can change those records and upload that club's images. New users are denied by default.

## 3. Add Admin and Club accounts

Create each staff account in Firebase Authentication. Then assign its role with the included Admin SDK helper. Set up Application Default Credentials or `GOOGLE_APPLICATION_CREDENTIALS` using a private service-account key stored outside this project.

```powershell
$env:FIREBASE_PROJECT_ID = "your-firebase-project-id"
$env:GOOGLE_APPLICATION_CREDENTIALS = "C:\private\firebase-admin-service-account.json"
npm --prefix scripts install
node scripts/set-user-role.cjs admin@example.com admin
node scripts/set-user-role.cjs club@example.com club club-document-id
```

The Admin user gets the `admin` claim. A Club user gets the `clubId` claim. The club ID must match a document in Firestore's `clubs` collection. Ask each user to sign out and in again after a claim change.

## 4. Configure the mobile app

In Firebase Console, copy the project ID, Web API key, sender ID, Storage bucket, and Android/iOS App IDs from Project Settings. These client identifiers are not service-account secrets. Provide them as Dart defines at build time. The application refuses Firebase initialization when required identifiers are blank and falls back to review mode only in debug builds.

```powershell
flutter build appbundle --release `
  --dart-define=CSN_FB_API_KEY=YOUR_WEB_API_KEY `
  --dart-define=CSN_FB_SENDER_ID=YOUR_SENDER_ID `
  --dart-define=CSN_FB_PROJECT_ID=YOUR_PROJECT_ID `
  --dart-define=CSN_FB_STORAGE_BUCKET=YOUR_STORAGE_BUCKET `
  --dart-define=CSN_FB_ANDROID_APP_ID=YOUR_ANDROID_APP_ID
```

For iOS use `CSN_FB_IOS_APP_ID` and build from macOS/Xcode with the same project values. The release package ID and bundle ID are currently both `com.csnlive.app`; do not change them after creating the store entries.

On the signing Mac, build the iOS archive with the Firebase app ID and same project values:

```bash
flutter build ipa --release \
  --dart-define=CSN_FB_API_KEY=YOUR_WEB_API_KEY \
  --dart-define=CSN_FB_SENDER_ID=YOUR_SENDER_ID \
  --dart-define=CSN_FB_PROJECT_ID=YOUR_PROJECT_ID \
  --dart-define=CSN_FB_STORAGE_BUCKET=YOUR_STORAGE_BUCKET \
  --dart-define=CSN_FB_IOS_APP_ID=YOUR_IOS_APP_ID
```

Xcode signing team, provisioning profile, and App Store Connect access are still required.

## Data layout

- `clubs/{clubId}`: public club details and logo download URL.
- The app reads the collections live. An Admin or Club save appears on every signed-in and public phone within a second or two. No new APK is needed for a content change.
- The app can delete a club or an event. A club delete also removes that club's events.
- `events/{eventId}`: event details, club ID, scheduled start/end, status mode, thumbnail URL, and YouTube link.
- `club-assets/{clubId}/...`: uploaded club logo and event poster images.
- Firebase Authentication custom claims: platform Admin or a single Club ID.
- Camera stream links (RTSP, RTSPS, RTMP, RTMPS and HTTP/HTTPS HLS), OBS overlay URLs, generated camera QR codes, and recorded videos are not uploaded to Firebase. QRs contain the camera connection details, and recordings remain on the phone.

Event cards subscribe to Firestore updates. Scheduled events derive Upcoming/Live/Completed from their start and end times on every device. A Club or Admin can turn off automatic timing and set the status manually.

## Before enabling Firebase in a live app

Start with a test Firebase project. Test account role claims and Firestore/Storage rules with the Firebase Emulator Suite or a dedicated test project. Confirm billing plan, storage quotas, database region, retention, backups, and owner access. Then use the owner's production project IDs in the release build. Do not use the local demo credentials in store builds.
