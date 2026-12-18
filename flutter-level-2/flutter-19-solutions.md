# Lesson 19 solutions: Moving between screens

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make a DetailsScreen

```dart
// lib/details_screen.dart
import 'package:flutter/material.dart';

class DetailsScreen extends StatelessWidget {
  const DetailsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Details')),
      body: const Center(child: Text('Details')),
    );
  }
}
```

## Step 2. Push it on tap

In your list screen, import the file and push on tap:

```dart
import 'details_screen.dart';
```

```dart
        ListTile(
          title: const Text('Lunch'),
          onTap: () => Navigator.push(
            context,
            MaterialPageRoute(builder: (_) => const DetailsScreen()),
          ),
        ),
```

Tap the row: the details screen slides in, and the app bar has a back arrow.

## Step 3. Pass the expense name in

Add a field and a required constructor parameter:

```dart
class DetailsScreen extends StatelessWidget {
  const DetailsScreen({super.key, required this.name});

  final String name;
  // in build: AppBar(title: Text(name)) and Text('Details of $name')
}
```

```dart
            MaterialPageRoute(builder: (_) => DetailsScreen(name: 'Lunch')),
```

## Step 4. Return a value

On the details screen, a button that closes it with a value:

```dart
            FilledButton(
              onPressed: () => Navigator.pop(context, 'saved'),
              child: const Text('Save'),
            ),
```

On the list screen, `await` the push:

```dart
          onTap: () async {
            final result = await Navigator.push<String>(
              context,
              MaterialPageRoute(builder: (_) => const DetailsScreen(name: 'Lunch')),
            );
            print('Result: $result');
          },
```

Tap Save: the details screen closes and `Result: saved` prints.

## Step 5. Press Android back with nothing typed

Open the details screen again and press the Android back button (or the arrow in the app bar). It prints `Result: null`. Going back without `pop(context, value)` gives no value, so always handle `null`.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: ListScreen()));

class ListScreen extends StatelessWidget {
  const ListScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Expenses')),
      body: ListView(
        children: [
          ListTile(
            title: const Text('Lunch'),
            onTap: () async {
              final result = await Navigator.push<String>(
                context,
                MaterialPageRoute(builder: (_) => const DetailsScreen(name: 'Lunch')),
              );
              print('Result: $result');
            },
          ),
        ],
      ),
    );
  }
}

class DetailsScreen extends StatelessWidget {
  const DetailsScreen({super.key, required this.name});

  final String name;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(name)),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('Details of $name'),
            FilledButton(
              onPressed: () => Navigator.pop(context, 'saved'),
              child: const Text('Save'),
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
// start on Home
Navigator.push(context, ... ListScreen());
Navigator.push(context, ... DetailsScreen());
Navigator.push(context, ... EditScreen());
Navigator.pop(context);
Navigator.pop(context);
```

**Answer:** ListScreen

The stack is Home, List, Details, Edit. Two pops remove Edit and Details, so List is on top.
