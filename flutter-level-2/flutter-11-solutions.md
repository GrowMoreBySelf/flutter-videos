# Lesson 11 solutions: Everything is a widget

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Open my_first_app from lesson 1

In the terminal, `code my_first_app`, or File > Open Folder > `my_first_app`. Open `lib/main.dart`.

## Step 2. Replace the body of the Scaffold

In `_MyHomePageState.build`, replace the whole `body:` with:

```dart
      body: const Column(
        children: [
          Text('Spent this month'),
          Text('₹ 12,450'),
        ],
      ),
```

Save with Ctrl + S. The two lines show at the top left, one under the other.

## Step 3. Add a Row of 3 icons and a button

Add them to the Column's children:

```dart
      body: Column(
        children: [
          const Text('Spent this month'),
          const Text('₹ 12,450'),
          const Row(
            children: [
              Icon(Icons.home),
              Icon(Icons.bolt),
              Icon(Icons.shopping_cart),
            ],
          ),
          ElevatedButton(
            onPressed: () {},
            child: const Text('Add expense'),
          ),
        ],
      ),
```

The `const` moved from the Column to each child, because the button's `onPressed` function is not a constant.

## Step 4. Open the Widget Inspector

With the app running (F5), press Ctrl + Shift + P, type **Flutter: Open DevTools** and pick **Widget Inspector**. You should see the tree: MyApp > MaterialApp > MyHomePage > Scaffold > Column > Text, Text, Row (with 3 Icons) and ElevatedButton. Click a widget in the tree and it is highlighted on the emulator.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'My First App',
      theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple)),
      home: Scaffold(
        appBar: AppBar(title: const Text('My First App')),
        body: Column(
          children: [
            const Text('Spent this month'),
            const Text('₹ 12,450'),
            const Row(
              children: [
                Icon(Icons.home),
                Icon(Icons.bolt),
                Icon(Icons.shopping_cart),
              ],
            ),
            ElevatedButton(
              onPressed: () {},
              child: const Text('Add expense'),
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
Center(
  child: Padding(
    padding: EdgeInsets.all(16),
    child: Text('Hello'),
  ),
)
```

**Answer:** 3

Center, Padding and Text. EdgeInsets is not a widget. It is just a value that says how much space.
