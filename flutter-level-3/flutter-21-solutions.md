# Lesson 21 solutions: Packages and pubspec

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add intl

In the terminal, in your app's folder:

```bash
flutter pub add intl
```

It adds intl to `pubspec.yaml` and downloads it.

## Step 2. Open pubspec.yaml and pubspec.lock

In `pubspec.yaml` you find a range, for example:

```yaml
dependencies:
  intl: ^0.20.2
```

`^0.20.2` means "0.20.2 or any newer version that is still 0.20.x". In `pubspec.lock` you find the exact version that was downloaded:

```yaml
  intl:
    dependency: "direct main"
    version: "0.20.2"
```

You edit `pubspec.yaml`. Flutter writes `pubspec.lock`, so everyone who builds the app gets the same versions. Your numbers may be newer.

## Step 3. Format one amount in rupees

```dart
import 'package:intl/intl.dart';
```

```dart
  final rupees = NumberFormat.currency(locale: 'en_IN', symbol: '₹ ', decimalDigits: 0);
  print(rupees.format(1234567)); // ₹ 12,34,567
```

`en_IN` groups the digits the Indian way: lakhs and crores.

## Step 4. Format today's date

```dart
  print(DateFormat('d MMM yyyy').format(DateTime.now())); // for example 18 Dec 2026
```

Try other patterns: `'EEEE'` gives the day name, `'dd/MM/yy'` gives 18/12/26.

## Step 5. See what's newer

```bash
flutter pub outdated
```

It lists each package with Current (what you have), Upgradable (newest inside your range) and Latest. `flutter pub upgrade` moves you to Upgradable. Going to a Latest outside your range means changing the range in `pubspec.yaml`, and may need code changes.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';

void main() => runApp(const MaterialApp(home: FormatScreen()));

class FormatScreen extends StatelessWidget {
  const FormatScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final rupees = NumberFormat.currency(locale: 'en_IN', symbol: '₹ ', decimalDigits: 0);
    final today = DateFormat('d MMM yyyy').format(DateTime.now());
    return Scaffold(
      appBar: AppBar(title: const Text('Formatting')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(rupees.format(1234567), style: const TextStyle(fontSize: 32)),
            Text(today),
          ],
        ),
      ),
    );
  }
}
```

## Quick check from the video

```dart
A)  0.19.0
B)  0.20.9
C)  0.21.0
D)  1.0.0
```

**Answer:** B) 0.20.9

Below 1.0, ^0.20.2 means >=0.20.2 and <0.21.0. Only 0.20.9 fits.
