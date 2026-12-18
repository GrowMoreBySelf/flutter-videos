# Lesson 18 solutions: Lists with ListView.builder

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make a list of 1000 strings

In the State class:

```dart
  final rows = List.generate(1000, (i) => 'Expense $i');
```

## Step 2. Show them with ListView.builder

```dart
      body: ListView.builder(
        itemCount: rows.length,
        itemBuilder: (c, i) => ListTile(title: Text(rows[i])),
      ),
```

The list scrolls smoothly, even with 1000 rows.

## Step 3. Print inside itemBuilder and scroll

```dart
        itemBuilder: (c, i) {
          print('building $i');
          return ListTile(title: Text(rows[i]));
        },
```

When the screen opens, only about the first 15 to 20 rows print. As you scroll, new numbers print as each row comes into view. Rows are built only when they are needed, which is why a long list stays fast.

## Step 4. Add with a FAB

```dart
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => rows.add('New one')),
        child: const Icon(Icons.add),
      ),
```

Scroll to the end: each tap adds a `New one` row there.

## Step 5. Put it under a title in a Column

```dart
      body: Column(
        children: [
          const Padding(
            padding: EdgeInsets.all(16),
            child: Text('All expenses', style: TextStyle(fontSize: 22)),
          ),
          ListView.builder(...), // error
        ],
      ),
```

The screen stays blank and the Debug Console says:

```text
Vertical viewport was given unbounded height.
```

A Column lets its children be as tall as they like, and a ListView wants to be as tall as possible, so neither knows the height. Wrap the list in `Expanded` so it takes the space that is left:

```dart
          Expanded(
            child: ListView.builder(
              itemCount: rows.length,
              itemBuilder: (c, i) => ListTile(title: Text(rows[i])),
            ),
          ),
```

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: ExpenseList()));

class ExpenseList extends StatefulWidget {
  const ExpenseList({super.key});

  @override
  State<ExpenseList> createState() => _ExpenseListState();
}

class _ExpenseListState extends State<ExpenseList> {
  final rows = List.generate(1000, (i) => 'Expense $i');

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Expenses')),
      body: Column(
        children: [
          const Padding(
            padding: EdgeInsets.all(16),
            child: Text('All expenses', style: TextStyle(fontSize: 22)),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: rows.length,
              itemBuilder: (c, i) {
                print('building $i');
                return ListTile(title: Text(rows[i]));
              },
            ),
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => rows.add('New one')),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

## Quick check from the video

```dart
ListView.builder(
  itemCount: 1000,
  itemBuilder: (context, i) {
    print('building $i');
    return ListTile(title: Text('Row $i'));
  },
)
```

**Answer:** About 10, not 1000

Only the rows on screen, plus a small cache, are built. Scroll, and the console prints more.
