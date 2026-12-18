# Lesson 2 solutions: Variables and types

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make the practice project

```bash
dart create -t console dart_practice
cd dart_practice
code .
```

Your code goes in `bin/dart_practice.dart`. Run it any time with `dart run`.

## Step 2. Create four variables in main()

```dart
void main() {
  String item = 'Tea';
  double amount = 20.0;
  int count = 3;
  bool isPaid = true;
}
```

## Step 3. Print one sentence about them

```dart
  print('$count x $item = ${amount * count}');
  print('Paid: $isPaid');
```

Run `dart run`. You should see:

```text
3 x Tea = 60.0
Paid: true
```

Use `$name` for a plain variable and `${...}` for anything with a calculation.

## Step 4. Break it on purpose

Make `item` final, then try to change it:

```dart
  final String item = 'Tea';
  item = 'Rent';
```

VS Code underlines the line in red and `dart run` stops with:

```text
Error: Can't assign to the final variable 'item'.
```

A `final` variable is set once. Delete the `item = 'Rent';` line to fix it.

## Everything together

```dart
// bin/dart_practice.dart
void main() {
  final String item = 'Tea';
  double amount = 20.0;
  int count = 3;
  bool isPaid = true;

  print('$count x $item = ${amount * count}');
  print('Paid: $isPaid');
}
```

## Quick check from the video

```dart
var price = 100;
price = price + 50;
print('Total: $price');
print('Double: ${price * 2}');
```

**Answer:** Total: 150 / Double: 300

price becomes 150. Then ${price * 2} calculates 300 before printing.
