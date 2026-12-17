# Lesson 15 hands-on: Text, icons, images and assets

Pause the video after each step.

1. Style a total
   - `Text('₹ 12,400', style: TextStyle(fontSize: 40, fontWeight: FontWeight.bold))`
2. A row of category icons
   - `Icon(Icons.restaurant), Icon(Icons.directions_car), Icon(Icons.bolt)`
3. Add your own picture as an asset
   - assets/images/logo.png, then register it in pubspec.yaml
4. Show it
   - `Image.asset('assets/images/logo.png', width: 120)`
5. Break it, then fix it
   - misspell the path, read the error, hot restart

## Quick check from the video

```dart
# pubspec.yaml
flutter:
  assets:
    - assets/images/

// main.dart
Image.asset('assets/Images/logo.png')
```

<details><summary>Answer</summary>

No: 'Images' ≠ 'images'

Asset paths are case-sensitive. The folder is images, with a small i, so Flutter cannot find Images.

</details>
