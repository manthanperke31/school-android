# School pickup check (Android)

Here is a Android project in Kotlin that handles this case. Makes sure the adult collecting a child is on the approved list.

Staff capture a face at the gate and the match runs against the approved guardians.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

Fixes and questions are welcome. Open an issue if something breaks.
