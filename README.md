# Threads Saver (Android source project)

A minimal native Android starter project for Galaxy S24 Ultra.

## Included
- Android share-sheet receiver (`ACTION_SEND`, plain text)
- Paste a public Threads post URL
- Best-effort extraction of Open Graph image/video and direct media URLs
- DownloadManager saves media under `Pictures/ThreadsSaver` or `Movies/ThreadsSaver`
- Local library list for saved items
- No Threads login or credential collection

## Important limitation
Threads does not provide a stable, unauthenticated public media-download API. Public post HTML can be blocked, dynamically rendered, rate-limited, or omit carousel assets. This project therefore performs best-effort extraction only; it cannot guarantee video, audio, original quality, or complete carousel downloads. It does not bypass private-account restrictions, authentication, DRM, or access controls. Use only content you own or have permission to save.

## Build
Open this folder in Android Studio (Hedgehog or newer), allow Gradle sync, then Build > Build Bundle(s) / APK(s) > Build APK(s).
- applicationId: `kr.co.threadssaver`
- minSdk: 26
- targetSdk: 35
- compileSdk: 35

This environment did not run an Android SDK/Gradle build, so the included project is source code, not a verified APK.


## Build APK using GitHub Actions (no local Android Studio required)
1. Create a GitHub repository and upload the contents of this project.
2. Open the repository's **Actions** tab.
3. Select **Build Threads Saver APK** and press **Run workflow** (or push to main/master).
4. When the workflow completes, open its run and download the `Threads-Saver-debug-apk` artifact.
5. Extract the artifact ZIP; it contains `app-debug.apk`. Transfer it to the Galaxy S24 Ultra and install it.

The APK produced by this workflow is a debug-signed test build, not a Play Store release.
