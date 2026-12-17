# Lesson 21 hands-on: Packages and pubspec

Pause the video after each step.

1. Add intl
   - `flutter pub add intl`
2. Open pubspec.yaml and pubspec.lock
   - find intl in both. Note the range vs the exact version.
3. Format one amount in rupees
   - `NumberFormat.currency(locale: 'en_IN', symbol: '₹ ', decimalDigits: 0)`
4. Format today's date
   - `DateFormat('d MMM yyyy').format(DateTime.now())`
5. See what's newer
   - `flutter pub outdated`

## Quick check from the video

```dart
A)  0.19.0
B)  0.20.9
C)  0.21.0
D)  1.0.0
```

<details><summary>Answer</summary>

B) 0.20.9

Below 1.0, ^0.20.2 means >=0.20.2 and <0.21.0. Only 0.20.9 fits.

</details>
