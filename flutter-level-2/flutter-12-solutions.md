# Lesson 12 solutions: StatefulWidget and setState

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make a StatefulWidget

Create `lib/tea_counter.dart`. Type `stf`, press Enter and name it `TeaCounter`. VS Code writes two classes: `TeaCounter` (the widget) and `_TeaCounterState` (where the data lives). Add `import 'package:flutter/material.dart';` at the top if it is missing.

## Step 2. Add state and a button

```dart
class _TeaCounterState extends State<TeaCounter> {
  int cups = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        Text('Cups today: $cups', style: const TextStyle(fontSize: 24)),
        ElevatedButton(
          onPressed: () => setState(() => cups++),
          child: const Text('Add a cup'),
        ),
      ],
    );
  }
}
```

## Step 3. Show it on the home screen

In `lib/main.dart`, import the file and use it as the body:

```dart
import 'tea_counter.dart';
```

```dart
      body: const Center(child: TeaCounter()),
```

Tap the button: the number goes up each time.

## Step 4. Break it, then fix it

Change the button to `onPressed: () => cups++,` and tap three times. The screen still says 0, though `cups` is 3 in memory, because Flutter was never told to draw again. Press Ctrl + S: the hot reload rebuilds and 3 suddenly appears. Put `setState` back.

## Step 5. Add a Reset button and initState

```dart
  @override
  void initState() {
    super.initState();
    print('started');
  }
```

```dart
        TextButton(
          onPressed: () => setState(() => cups = 0),
          child: const Text('Reset'),
        ),
```

`started` prints once in the Debug Console, when the widget first appears. Tapping the buttons runs `build` again, but not `initState`.

## Everything together

```dart
// lib/tea_counter.dart
import 'package:flutter/material.dart';

class TeaCounter extends StatefulWidget {
  const TeaCounter({super.key});

  @override
  State<TeaCounter> createState() => _TeaCounterState();
}

class _TeaCounterState extends State<TeaCounter> {
  int cups = 0;

  @override
  void initState() {
    super.initState();
    print('started');
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        Text('Cups today: $cups', style: const TextStyle(fontSize: 24)),
        ElevatedButton(
          onPressed: () => setState(() => cups++),
          child: const Text('Add a cup'),
        ),
        TextButton(
          onPressed: () => setState(() => cups = 0),
          child: const Text('Reset'),
        ),
      ],
    );
  }
}
```

## Quick check from the video

```dart
int count = 0;

onPressed: () {
  count += 2;
  setState(() {});
},

Text('Count: $count')
```

**Answer:** Count: 6

Each tap adds 2 and then calls setState, so build runs again. It works, but experts put the change inside setState.
