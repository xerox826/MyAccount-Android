# My Accounts — Android APK project

This wraps the supplied standalone Voboghure / My Wallet HTML app in an Android WebView. It keeps the original interface and local data storage. Backup/Excel exports are routed to `Downloads/MyAccounts`; backup restore uses Android's file picker.

## Build an APK without installing Android Studio
1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and press **Run workflow** (or push to `main`).
4. Open the completed workflow run, download the `MyAccounts-debug-apk` artifact, and extract `app-debug.apk`.
5. Transfer `app-debug.apk` to your Android phone and install it. Android may ask you to allow installation from that source.

The generated APK is a debug/sideload APK, not a Play Store release. Keep your in-app backup files safe; clearing app data or uninstalling may erase locally stored wallet records.
