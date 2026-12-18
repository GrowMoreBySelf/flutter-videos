# Lesson 16 solutions: Buttons and taps

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add all four buttons

```dart
          FilledButton(onPressed: () {}, child: const Text('Save')),
          ElevatedButton(onPressed: () {}, child: const Text('Add')),
          OutlinedButton(onPressed: () {}, child: const Text('Edit')),
          TextButton(onPressed: () {}, child: const Text('Cancel')),
```

FilledButton is the strongest, for the main action. TextButton is the quietest. Set `onPressed: null` on one and it turns grey: that is how a button is disabled.

## Step 2. Make Save print a message

```dart
  void save() => print('Saved');
```

```dart
          FilledButton(onPressed: save, child: const Text('Save')),
```

Write `onPressed: save`, with no brackets. `onPressed: save()` would call `save` once while building, print `Saved` straight away, and give the button nothing to run on a tap.

## Step 3. Add a FAB that adds 1 expense

```dart
  int count = 0;

  void add() => setState(() => count++);
```

```dart
      floatingActionButton: FloatingActionButton(
        onPressed: add,
        child: const Icon(Icons.add),
      ),
```

Show `Text('Expenses: $count')` in the body and watch it go up.

## Step 4. Show a SnackBar with UNDO

```dart
  void add() {
    setState(() => count++);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: const Text('Expense added'),
        action: SnackBarAction(
          label: 'UNDO',
          onPressed: () => setState(() => count--),
        ),
      ),
    );
  }
```

## Step 5. Long-press a row

```dart
          GestureDetector(
            onLongPress: () => print('Long-pressed Lunch'),
            child: const Padding(
              padding: EdgeInsets.all(16),
              child: Text('Lunch · ₹ 250'),
            ),
          ),
```

A short tap does nothing. Hold for about half a second and the message prints.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: ButtonsScreen()));

class ButtonsScreen extends StatefulWidget {
  const ButtonsScreen({super.key});

  @override
  State<ButtonsScreen> createState() => _ButtonsScreenState();
}

class _ButtonsScreenState extends State<ButtonsScreen> {
  int count = 0;

  void save() => print('Saved');

  void add() {
    setState(() => count++);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: const Text('Expense added'),
        action: SnackBarAction(
          label: 'UNDO',
          onPressed: () => setState(() => count--),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Buttons')),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Text('Expenses: $count', style: const TextStyle(fontSize: 24)),
          FilledButton(onPressed: save, child: const Text('Save')),
          ElevatedButton(onPressed: () {}, child: const Text('Add')),
          OutlinedButton(onPressed: () {}, child: const Text('Edit')),
          TextButton(onPressed: () {}, child: const Text('Cancel')),
          GestureDetector(
            onLongPress: () => print('Long-pressed Lunch'),
            child: const Padding(
              padding: EdgeInsets.all(16),
              child: Text('Lunch · ₹ 250'),
            ),
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: add,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

## Quick check from the video

```dart
void save() => print('Saved!');

FilledButton(
  onPressed: save(),
  child: Text('Save'),
)
```

**Answer:** During build, not on tap

save() has brackets, so it runs while the screen is built. Write onPressed: save to run it on tap.
