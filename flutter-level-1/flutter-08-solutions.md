# Lesson 8 solutions: Classes and objects

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Write the Expense class

Put this above `main()` (outside it):

```dart
class Expense {
  final String title;
  final double amount;
  final String category;

  Expense(this.title, this.amount, this.category);
}
```

`this.title` in the constructor copies the argument straight into the field.

## Step 2. Make 4 expense objects in a List

```dart
  final expenses = [
    Expense('Tea', 20, 'food'),
    Expense('Rent', 15000, 'rent'),
    Expense('Bus pass', 600, 'travel'),
    Expense('Groceries', 2300, 'food'),
  ];
  print(expenses.length); // 4
```

## Step 3. Add a method and use it

Add the method inside the class:

```dart
  String label() => '$title: ₹$amount';
```

Then loop:

```dart
  for (final e in expenses) {
    print(e.label());
  }
```

You should see:

```text
Tea: ₹20.0
Rent: ₹15000.0
Bus pass: ₹600.0
Groceries: ₹2300.0
```

## Step 4. Find classes in your budget app

In your budget app, press Ctrl + Shift + F and search for `class `. Open a few results. For each class, look at the fields at the top (its data) and the methods below them (what it can do). Most screens are classes too, which you meet in lesson 11.

## Everything together

```dart
// bin/dart_practice.dart
class Expense {
  final String title;
  final double amount;
  final String category;

  Expense(this.title, this.amount, this.category);

  String label() => '$title: ₹$amount';
}

void main() {
  final expenses = [
    Expense('Tea', 20, 'food'),
    Expense('Rent', 15000, 'rent'),
    Expense('Bus pass', 600, 'travel'),
    Expense('Groceries', 2300, 'food'),
  ];
  print(expenses.length);
  for (final e in expenses) {
    print(e.label());
  }
}
```

## Quick check from the video

```dart
class Counter {
  int value = 0;
  void add() => value++;
}

final a = Counter();
final b = Counter();
a.add();  a.add();  b.add();
print('${a.value} ${b.value}');
```

**Answer:** 2 1

a and b are separate objects. Each has its own value box, so a counts 2 and b counts 1.
