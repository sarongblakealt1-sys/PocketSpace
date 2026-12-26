# PocketSpace Android project

This is a minimal Android WebView wrapper around the PocketSpace HTML app.

## Build in the cloud (phone-friendly)

1. Extract this ZIP on your phone.
2. Create a new GitHub repository named `PocketSpace`.
3. Upload the *contents* of this folder to the repository root (including the hidden `.github` folder).
4. Open the repository's **Actions** tab.
5. Select **Build PocketSpace APK**, then **Run workflow** (or push to `main`).
6. When the workflow finishes, open its run and download the `PocketSpace-debug-APK` artifact.
7. Extract the downloaded artifact ZIP to get `app-debug.apk`.

This workflow creates a debug APK for personal testing. It is not a Play Store release build.
Keep your source repository private if you do not want the source code public.

## App details

- App name: PocketSpace
- Package: com.pocketspace.app
- Minimum Android: API 24 (Android 7.0)
- Data: notes and tasks are stored locally in the app's WebView storage.

No network permission is requested.
