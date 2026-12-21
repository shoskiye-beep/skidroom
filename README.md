# Skidroom

UI mockup of a Discord-style chat app, built with Kotlin + Jetpack Compose.
Green theme, local sample data only — no backend, no networking, no real accounts.

## Screens
- Home: server rail (left) + channel list, switchable to a Direct Messages list
- Chat: channel messages with a working local-only input box (appends to the
  in-memory list, nothing is sent anywhere or persisted)
- Direct Messages: same pattern as channels, one-on-one
- Call: a static voice-call UI with a running timer and mute/end buttons —
  it does not actually capture or transmit audio

All content (servers, channels, messages, DM list) comes from
`data/SampleData.kt`. Edit that file to change what's shown.

## Opening the project
1. Open this folder in Android Studio (Koala or newer recommended).
2. Let Gradle sync — it will download the Gradle 8.7 distribution and all
   dependencies, so you'll need an internet connection the first time.
3. Run on an emulator or device with API 24+.

## Honest status — what I have and haven't verified
- **Not compiled or run.** I wrote this without network access or an Android
  SDK/emulator in this environment, so I could not build or launch it myself.
- The Gradle/AGP/Compose/Navigation version numbers are ones I believe are
  mutually compatible as of my training data, but I have not run a real
  Gradle sync against them. If Android Studio flags a version mismatch on
  sync, that's the first thing to fix.
- The Gradle wrapper jar binary (`gradle/wrapper/gradle-wrapper.jar`) is not
  included, since I can't produce that binary here. Android Studio's own
  bundled Gradle will still be able to import and sync the project; if you
  specifically need `./gradlew` to work from a terminal, run
  `gradle wrapper --gradle-version 8.7` once inside the project folder to
  generate it.
- Icons are a simple generated placeholder (a green speech-bubble), not
  final app art.

## Building without Android Studio (GitHub Actions)
This project includes `.github/workflows/build.yml`. If you push this repo
to GitHub, it builds a debug APK in the cloud automatically — no local
Android Studio, SDK, or emulator needed:

1. Push this folder's contents to a GitHub repository.
2. Go to the repo's **Actions** tab — a "Build APK" run should start
   automatically (or trigger it manually with "Run workflow").
3. When it finishes (green check), open the run and download the
   **skidroom-debug-apk** artifact — it's a zip containing `app-debug.apk`.
4. Transfer that APK to your phone and tap it to install. You'll need to
   allow "install from unknown sources" for whichever app you used to open
   it (Files, Gmail, etc.) the first time.

**Status**: this workflow file is written to the best current GitHub
Actions practice I know, but I have not run it myself — I have no way to
trigger GitHub Actions from here. If it fails, paste me the error from the
Actions log and I'll fix it.

## Known gaps (by design, since this is a mockup)
- No authentication, no real servers/users, no persistence between app
  launches — everything resets when the app restarts.
- The call screen has no audio pipeline; it's UI only.
- No settings screen, search, or notifications.
