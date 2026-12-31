# Candy Crush AI — Android starter project

This is a **starter project**, not a finished autonomous Candy Crush player.

## What is included
- Android app shell.
- Accessibility-service declaration for Android 11+.
- On-device text recognition dependency.
- Purchase-language detection helper that fails closed.
- Emergency stop flag and GitHub Actions APK build workflow.

## What is not implemented yet
- Candy-board grid detection and candy classification.
- Match-three move search and special-candy strategy.
- A user-controlled play loop with screen capture and gesture dispatch.
- Reliable purchase-screen classification across all dialogs.

The app intentionally performs **no taps and no purchases** in this starter version. Do not enable automation in a live game until the recognition and safety checks have been tested.

## Build an APK without a computer
1. Create a GitHub account if you do not have one.
2. Create a new repository and upload the contents of this project.
3. Open the repository's **Actions** tab.
4. Run **Build Android APK** (or push to the `main` branch).
5. Open the completed workflow run and download the `CandyCrushAI-debug-apk` artifact.
6. Extract the ZIP on your phone and install `app-debug.apk`. Android may ask you to allow installs from that source.

## Important
- No root access is required for the intended accessibility-based approach.
- Android will ask you to explicitly enable the accessibility service.
- Accessibility access is powerful. Only enable this for software you trust.
- This project does not bypass Google Play payment flows or game protections.
