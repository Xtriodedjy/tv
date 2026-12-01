# Xtrio Ludo

An offline Android Ludo game for one person playing against 1–3 computer opponents.

## Open and run

Open this folder in Android Studio and let Gradle sync, or build from Windows PowerShell with `.\gradlew.bat assembleDebug`. Run the `app` configuration on an Android emulator or device. The project uses Android Gradle Plugin 9.4.1, Gradle 9.6, JDK 17 or newer, and Android SDK 37.

## Preview the design

Open [preview.html](./preview.html) in a browser to preview the menu and game board. This is a visual mockup; it does not install or modify the Android app.

## Play

- Choose the number of bots and their difficulty, then tap **Start a game**.
- Roll a six to bring a token onto the board. Tap a highlighted token to move it.
- Exact rolls are required to reach home. Safe spaces prevent captures.
- Rolling a six, capturing a token, or reaching home grants another roll.
- Three consecutive sixes pass the turn.

The app runs locally and does not require an account or internet connection.

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Build tooling

The project is configured for Android Studio. It does not require additional app libraries.
