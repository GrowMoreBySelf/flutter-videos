# Lesson 22 solutions: State management with Provider

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add the package

```bash
flutter pub add provider
```

## Step 2. Make a model

```dart
// lib/expense_model.dart
import 'package:flutter/foundation.dart';

class ExpenseModel extends ChangeNotifier {
  final List<double> _amounts = [];

  List<double> get amounts => List.unmodifiable(_amounts);
  double get total => _amounts.fold(0, (sum, a) => sum + a);

  void add(double amount) {
    _amounts.add(amount);
    notifyListeners(); // tells every watching widget to rebuild
  }
}
```

## Step 3. Provide it in main()

```dart
void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => ExpenseModel(),
      child: const MyApp(),
    ),
  );
}
```

Everything under `MyApp`, on every screen, can now reach the same model.

## Step 4. Show the total with watch

```dart
    final total = context.watch<ExpenseModel>().total;
    return Text('Total: ₹ $total', style: const TextStyle(fontSize: 28));
```

`watch` rebuilds this widget each time the model calls `notifyListeners()`.

## Step 5. Add with read, on another screen

```dart
        FilledButton(
          onPressed: () {
            context.read<ExpenseModel>().add(250);
            Navigator.pop(context);
          },
          child: const Text('Add ₹ 250'),
        ),
```

Use `read` inside a button: you want to call the model once, not rebuild when it changes. Stop the app and press F5 first, because a new provider in `main()` needs a full restart. Go to the add screen, tap the button, and the total on the home screen is already 250.0 when you get back.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

class ExpenseModel extends ChangeNotifier {
  final List<double> _amounts = [];

  List<double> get amounts => List.unmodifiable(_amounts);
  double get total => _amounts.fold(0, (sum, a) => sum + a);

  void add(double amount) {
    _amounts.add(amount);
    notifyListeners();
  }
}

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => ExpenseModel(),
      child: const MaterialApp(home: HomeScreen()),
    ),
  );
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final total = context.watch<ExpenseModel>().total;
    return Scaffold(
      appBar: AppBar(title: const Text('Budget')),
      body: Center(
        child: Text('Total: ₹ $total', style: const TextStyle(fontSize: 28)),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => Navigator.push(
          context,
          MaterialPageRoute(builder: (_) => const AddScreen()),
        ),
        child: const Icon(Icons.add),
      ),
    );
  }
}

class AddScreen extends StatelessWidget {
  const AddScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Add')),
      body: Center(
        child: FilledButton(
          onPressed: () {
            context.read<ExpenseModel>().add(250);
            Navigator.pop(context);
          },
          child: const Text('Add ₹ 250'),
        ),
      ),
    );
  }
}
```

## Quick check from the video

```dart
void add(Expense e) {
  _items.add(e);
}

// total card
context.watch<ExpenseModel>().total
```

**Answer:** notifyListeners() is missing

The data changed, but nobody was told. Add notifyListeners() after _items.add(e).
