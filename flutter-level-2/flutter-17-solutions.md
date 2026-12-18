# Lesson 17 solutions: Text input and forms

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add a Note TextField

```dart
          const TextField(
            decoration: InputDecoration(labelText: 'Note'),
          ),
```

## Step 2. Read it with a controller

```dart
  final noteCtrl = TextEditingController();

  @override
  void dispose() {
    noteCtrl.dispose();
    super.dispose();
  }
```

```dart
          TextField(
            controller: noteCtrl,
            decoration: const InputDecoration(labelText: 'Note'),
          ),
          FilledButton(
            onPressed: () => print(noteCtrl.text),
            child: const Text('Save'),
          ),
```

Type `Lunch with team` and tap Save. The Debug Console prints `Lunch with team`.

## Step 3. Amount with a number pad

```dart
          TextField(
            controller: amountCtrl,
            keyboardType: TextInputType.number,
            decoration: const InputDecoration(labelText: 'Amount', prefixText: '₹ '),
          ),
```

Tap the field: the emulator shows the number keyboard.

## Step 4. Wrap both in a Form

Change both fields to `TextFormField`, give each a `validator`, and wrap them in a `Form` with a key. See the full screen below.

A validator returns `null` when the value is fine, or the error text to show.

## Step 5. Try to break it

| Note | Amount | What you see |
|---|---|---|
| empty | empty | Please write a note, and Please enter an amount |
| Lunch | abc | Numbers only |
| Lunch | -5 | Must be more than 0 |
| Lunch | 250 | no errors |

The last row passes both validators, so it prints `Saved Lunch: 250.0`.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: AddExpenseScreen()));

class AddExpenseScreen extends StatefulWidget {
  const AddExpenseScreen({super.key});

  @override
  State<AddExpenseScreen> createState() => _AddExpenseScreenState();
}

class _AddExpenseScreenState extends State<AddExpenseScreen> {
  final formKey = GlobalKey<FormState>();
  final noteCtrl = TextEditingController();
  final amountCtrl = TextEditingController();

  @override
  void dispose() {
    noteCtrl.dispose();
    amountCtrl.dispose();
    super.dispose();
  }

  void save() {
    if (!formKey.currentState!.validate()) return;
    final amount = double.parse(amountCtrl.text);
    print('Saved ${noteCtrl.text}: $amount');
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Add expense')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: formKey,
          child: Column(
            children: [
              TextFormField(
                controller: noteCtrl,
                decoration: const InputDecoration(labelText: 'Note'),
                validator: (v) =>
                    (v == null || v.trim().isEmpty) ? 'Please write a note' : null,
              ),
              TextFormField(
                controller: amountCtrl,
                keyboardType: TextInputType.number,
                decoration: const InputDecoration(labelText: 'Amount', prefixText: '₹ '),
                validator: (v) {
                  if (v == null || v.trim().isEmpty) return 'Please enter an amount';
                  final n = double.tryParse(v);
                  if (n == null) return 'Numbers only';
                  if (n <= 0) return 'Must be more than 0';
                  return null;
                },
              ),
              const SizedBox(height: 16),
              FilledButton(onPressed: save, child: const Text('Save')),
            ],
          ),
        ),
      ),
    );
  }
}
```

## Quick check from the video

```dart
validator: (value) {
  final n = double.tryParse(value ?? '');
  if (n == null) return 'Not a number';
  if (n <= 0) return 'Must be more than 0';
  return null;
}
```

**Answer:** 'Not a number'

tryParse('abc') gives null, so the first check returns the error. The field shows it in red.
