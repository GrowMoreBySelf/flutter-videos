# Lesson 33 hands-on: Release to the Play Store

Pause the video after each step.

1. Set name, icon, application ID and version
   - `AndroidManifest.xml, pubspec.yaml`
2. Create the upload key; back it up
   - `keytool -genkey ... -alias upload`
3. Add key.properties and *.jks to .gitignore
   - `check with: git status`
4. Build the bundle
   - `flutter build appbundle`
5. Install the release build on your emulator
   - `flutter run --release`

## Quick check from the video

```dart
version: 1.0.0+1
A) Change the applicationId
B) Change it to 1.0.1+2
C) Make a new keystore
```

<details><summary>Answer</summary>

B) 1.0.1+2

Every upload needs a bigger version code (+2). Never change the application ID or key.

</details>
