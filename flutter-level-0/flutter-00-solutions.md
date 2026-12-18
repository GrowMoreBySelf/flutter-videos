# Lesson 0 solutions: Look around your project

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Check your tools

In VS Code, press Ctrl + ` (back tick) to open the terminal, then type:

```bash
flutter doctor
```

You should see a green tick next to Flutter, Android toolchain, Android Studio, VS Code and Connected device. If a line has a red cross, read the hint under it. The most common ones:

- **Android licenses not accepted:** run `flutter doctor --android-licenses` and type `y` for each one.
- **No connected device:** start the emulator from Android Studio's Device Manager, or from VS Code with Ctrl + Shift + P > Flutter: Launch Emulator.
- **cmdline-tools missing:** Android Studio > Settings > Languages & Frameworks > Android SDK > SDK Tools, tick Android SDK Command-line Tools, then Apply.

Run `flutter doctor` again after each fix.

## Step 2. Find your code

File > Open Folder, pick your budget app folder. In the Explorer, open `lib`, then `main.dart`. Near the top you find:

```dart
void main() {
  runApp(const MyApp());
}
```

`main()` is the first function that runs. `runApp` puts your first widget on the screen.

## Step 3. Read the settings file

Open `pubspec.yaml`. It looks like this (your values can differ):

```yaml
name: budget_app            # the app's name, lower case with underscores
description: "A new Flutter project."
version: 1.0.0+1            # version name + build number

environment:
  sdk: ^3.5.0

dependencies:               # packages the app uses
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
```

`name:` is the app's name. Everything under `dependencies:` is a package your app uses.
