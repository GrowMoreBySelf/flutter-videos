# Lesson 26 solutions: Animations

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Animate a box

```dart
  bool big = false;
```

```dart
          GestureDetector(
            onTap: () => setState(() => big = !big),
            child: AnimatedContainer(
              duration: const Duration(milliseconds: 400),
              width: big ? 300 : 120,
              height: 120,
              color: big ? Colors.indigo : Colors.orange,
            ),
          ),
```

Tap the box: it grows and changes color smoothly. You only change the values; AnimatedContainer animates between them.

## Step 2. Try three curves

Add a curve and hot reload after each one:

```dart
              curve: Curves.easeOut,
```

`easeOut` starts fast and slows down. `bounceOut` bounces at the end like a ball. `elasticOut` overshoots and springs back.

## Step 3. Cross-fade your total

```dart
  int total = 1200;
```

```dart
          AnimatedSwitcher(
            duration: const Duration(milliseconds: 300),
            child: Text(
              '₹ $total',
              key: ValueKey(total),
              style: const TextStyle(fontSize: 36),
            ),
          ),
          TextButton(
            onPressed: () => setState(() => total += 250),
            child: const Text('Add ₹ 250'),
          ),
```

The `key` is what makes it work. A new key tells AnimatedSwitcher that this is a new child, so it fades the old number out and the new one in. Without the key it just swaps the text.

## Step 4. Add a Hero

On the list screen:

```dart
        ListTile(
          leading: const Hero(
            tag: 'expense-1',
            child: CircleAvatar(child: Icon(Icons.restaurant)),
          ),
          title: const Text('Lunch'),
          onTap: () => Navigator.push(
            context,
            MaterialPageRoute(builder: (_) => const DetailsScreen()),
          ),
        ),
```

On the details screen, the same tag:

```dart
      body: const Center(
        child: Hero(
          tag: 'expense-1',
          child: CircleAvatar(radius: 60, child: Icon(Icons.restaurant, size: 48)),
        ),
      ),
```

Tap the row: the small circle flies and grows into the big one. In a real list use each expense's id in the tag, because two Heroes on one screen can't share a tag.

## Step 5. Slow it down to study it

Open DevTools (Ctrl + Shift + P > Flutter: Open DevTools) and turn on **Slow animations** in the Inspector's toolbar. Or, for a quick test, set it in code at the top of `main()`:

```dart
import 'package:flutter/scheduler.dart';
```

```dart
  timeDilation = 5; // every animation runs 5 times slower
```

Remove the `timeDilation` line when you are done.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: AnimScreen()));

class AnimScreen extends StatefulWidget {
  const AnimScreen({super.key});

  @override
  State<AnimScreen> createState() => _AnimScreenState();
}

class _AnimScreenState extends State<AnimScreen> {
  bool big = false;
  int total = 1200;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Animations')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          GestureDetector(
            onTap: () => setState(() => big = !big),
            child: AnimatedContainer(
              duration: const Duration(milliseconds: 400),
              curve: Curves.easeOut,
              width: big ? 300 : 120,
              height: 120,
              color: big ? Colors.indigo : Colors.orange,
            ),
          ),
          const SizedBox(height: 24),
          AnimatedSwitcher(
            duration: const Duration(milliseconds: 300),
            child: Text(
              '₹ $total',
              key: ValueKey(total),
              style: const TextStyle(fontSize: 36),
            ),
          ),
          TextButton(
            onPressed: () => setState(() => total += 250),
            child: const Text('Add ₹ 250'),
          ),
          ListTile(
            leading: const Hero(
              tag: 'expense-1',
              child: CircleAvatar(child: Icon(Icons.restaurant)),
            ),
            title: const Text('Lunch'),
            onTap: () => Navigator.push(
              context,
              MaterialPageRoute(builder: (_) => const DetailsScreen()),
            ),
          ),
        ],
      ),
    );
  }
}

class DetailsScreen extends StatelessWidget {
  const DetailsScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Lunch')),
      body: const Center(
        child: Hero(
          tag: 'expense-1',
          child: CircleAvatar(radius: 60, child: Icon(Icons.restaurant, size: 48)),
        ),
      ),
    );
  }
}
```

## Quick check from the video

```dart
A) AnimationController + ScaleTransition
B) AnimatedContainer + setState
C) Hero
```

**Answer:** B) AnimatedContainer

A one-off change to a value is the job for implicit animations. Controllers are for repeating or fully controlled motion.
