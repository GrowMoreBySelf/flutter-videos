# Lesson 33 solutions: Release to the Play Store

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Set name, icon, application ID and version

- **Name on the phone:** in `android/app/src/main/AndroidManifest.xml`, set `android:label="Budget"` on the `<application>` tag.
- **Application ID:** in `android/app/build.gradle.kts` (or `build.gradle`), set `applicationId = "com.yourname.budget"`. It must be unique on the Play Store and can never change after the first upload.
- **Version:** in `pubspec.yaml`, `version: 1.0.0+1`. The part before `+` is what users see. The number after `+` must go up with every upload.
- **Icon:** the quickest way is the `flutter_launcher_icons` package:

```bash
flutter pub add dev:flutter_launcher_icons
```

```yaml
flutter_launcher_icons:
  android: true
  image_path: "assets/icon/icon.png"
```

```bash
dart run flutter_launcher_icons
```

Use a square PNG of at least 1024 x 1024.

## Step 2. Create the upload key; back it up

```bash
keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

It asks for a password and your name. Keep the file somewhere outside the project, for example your user folder, and make a backup copy on a pen drive or a cloud drive with its password. Without it you can't sign updates. If you lose it, Play support can reset the upload key, but it takes days.

## Step 3. Add key.properties and *.jks to .gitignore

Create `android/key.properties`:

```properties
storePassword=your-password
keyPassword=your-password
keyAlias=upload
storeFile=C:/Users/you/upload-keystore.jks
```

Add these lines to `.gitignore`:

```text
android/key.properties
*.jks
```

Then run:

```bash
git status
```

Neither file should be listed. If one is already committed, remove it from git with `git rm --cached android/key.properties`. Then load `key.properties` in `android/app/build.gradle.kts` and use it in `signingConfigs { create("release") { ... } }`, as shown in the video and in Flutter's "Build and release an Android app" guide.

## Step 4. Build the bundle

```bash
flutter build appbundle
```

The file is `build/app/outputs/bundle/release/app-release.aab`. That is what you upload to the Play Console (Create app > Testing > Internal testing is the best place to start).

## Step 5. Install the release build on your emulator

```bash
flutter run --release
```

Try every screen. Release mode is faster than debug mode, has no debug banner, and is what your users get. Check that the internet still works: a missing `INTERNET` permission only shows up in release builds.

## Quick check from the video

```dart
version: 1.0.0+1
A) Change the applicationId
B) Change it to 1.0.1+2
C) Make a new keystore
```

**Answer:** B) 1.0.1+2

Every upload needs a bigger version code (+2). Never change the application ID or key.
