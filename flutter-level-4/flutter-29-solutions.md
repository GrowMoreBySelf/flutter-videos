# Lesson 29 solutions: Testing

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

These solutions use the `Expense`, `ExpenseRepository` and `ExpenseViewModel` from lesson 28. Change the import paths to your app's name.

## Step 1. Create test/total_test.dart

```dart
// test/total_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:budget_app/data/expense.dart';

double totalOf(List<Expense> list) => list.fold(0, (sum, e) => sum + e.amount);

void main() {
  test('total adds all amounts', () {
    final list = [
      Expense(title: 'Tea', amount: 20),
      Expense(title: 'Lunch', amount: 50),
    ];
    expect(totalOf(list), 70);
  });
}
```

In a real app you test the code that your app already uses, such as the view model's `total`. Step 4 does that.

## Step 2. Run it

```bash
flutter test
```

You should see `+1: All tests passed!`.

## Step 3. Break the code on purpose, run again

Change the total to subtract instead of add: `(sum, e) => sum - e.amount`. Run `flutter test` again. It fails with:

```text
Expected: <70>
  Actual: <-70.0>
```

The test caught the bug before any user did. Put the `+` back.

## Step 4. Write a FakeRepo and test your view model

```dart
// test/view_model_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:budget_app/data/expense.dart';
import 'package:budget_app/data/expense_repository.dart';
import 'package:budget_app/ui/expense_view_model.dart';

class FakeRepo implements ExpenseRepository {
  final List<Expense> saved = [];

  @override
  Future<List<Expense>> all() async => List.of(saved);

  @override
  Future<void> add(Expense e) async => saved.add(e);
}

void main() {
  test('add saves the expense and updates the list', () async {
    final vm = ExpenseViewModel(FakeRepo());
    await vm.add(Expense(title: 'Tea', amount: 20));

    expect(vm.items.length, 1);
    expect(vm.total, 20);
  });
}
```

The fake keeps expenses in a list in memory, so the test needs no phone storage and runs in milliseconds.

## Step 5. Write one widget test for your add button

```dart
// test/add_button_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;

  @override
  Widget build(BuildContext context) => Scaffold(
        body: Text('Expenses: $count'),
        floatingActionButton: FloatingActionButton(
          onPressed: () => setState(() => count++),
          child: const Icon(Icons.add),
        ),
      );
}

void main() {
  testWidgets('tapping + adds an expense', (tester) async {
    await tester.pumpWidget(const MaterialApp(home: Counter()));
    expect(find.text('Expenses: 0'), findsOneWidget);

    await tester.tap(find.byIcon(Icons.add));
    await tester.pump(); // draw the next frame

    expect(find.text('Expenses: 1'), findsOneWidget);
  });
}
```

For your own app, pump your home screen (wrapped in its provider with the FakeRepo) instead of `Counter`. Tap, pump, expect: those three lines are the heart of every widget test.

## Quick check from the video

```dart
await tester.tap(find.byIcon(Icons.add));
expect(find.text('1'), findsOneWidget);  // fails
```

**Answer:** Missing pump()

setState marks the widget dirty, but only pump() runs the next frame.
