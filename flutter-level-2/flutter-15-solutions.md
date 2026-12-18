# Lesson 15 solutions: Text, icons, images and assets

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Style a total

```dart
          const Text(
            '₹ 12,400',
            style: TextStyle(fontSize: 40, fontWeight: FontWeight.bold),
          ),
```

## Step 2. A row of category icons

```dart
          const Row(
            mainAxisAlignment: MainAxisAlignment.spaceEvenly,
            children: [
              Icon(Icons.restaurant, size: 32, color: Colors.orange),
              Icon(Icons.directions_car, size: 32, color: Colors.blue),
              Icon(Icons.bolt, size: 32, color: Colors.amber),
            ],
          ),
```

## Step 3. Add your own picture as an asset

1. In the project's top folder, make the folders `assets/images`.
2. Copy a picture into it and name it `logo.png`.
3. In `pubspec.yaml`, under the `flutter:` section, add (two spaces before `assets:`, four before the dash):

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/
```

Save. VS Code runs `flutter pub get` for you. Assets need a full restart, so stop the app and press F5 again.

## Step 4. Show it

```dart
          Image.asset('assets/images/logo.png', width: 120),
```

## Step 5. Break it, then fix it

Change the path to `'assets/images/logoo.png'` and hot restart (Ctrl + Shift + F5). The picture is replaced by a red box with a cross, and the Debug Console says:

```text
Unable to load asset: "assets/images/logoo.png".
```

Fix the spelling and hot restart again. When the path is right but it still fails, check that `pubspec.yaml` lists the folder and that its indentation is exact.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: TotalScreen()));

class TotalScreen extends StatelessWidget {
  const TotalScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('This month')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Image.asset('assets/images/logo.png', width: 120),
            const SizedBox(height: 16),
            const Text(
              '₹ 12,400',
              style: TextStyle(fontSize: 40, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 16),
            const Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                Icon(Icons.restaurant, size: 32, color: Colors.orange),
                Icon(Icons.directions_car, size: 32, color: Colors.blue),
                Icon(Icons.bolt, size: 32, color: Colors.amber),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

## Quick check from the video

```dart
# pubspec.yaml
flutter:
  assets:
    - assets/images/

// main.dart
Image.asset('assets/Images/logo.png')
```

**Answer:** No: 'Images' ≠ 'images'

Asset paths are case-sensitive. The folder is images, with a small i, so Flutter cannot find Images.
