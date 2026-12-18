# Lesson 5 solutions: Functions

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Write addGst and call it 3 times

```dart
double addGst(double amount) => amount * 1.18;
```

```dart
  print(addGst(100));  // 118.0
  print(addGst(250));  // 295.0
  print(addGst(1000)); // 1180.0
```

`=>` is a short way to write a function that returns one expression.

## Step 2. Write a function that returns a bool

```dart
bool isOverBudget(double spent, double budget) {
  return spent > budget;
}
```

`isOverBudget(6000, 5000)` is `true`, and `isOverBudget(1000, 5000)` is `false`.

## Step 3. Use named parameters

```dart
void addExpense({required String title, double amount = 0}) {
  print('Added $title: ₹$amount');
}
```

Call it with names, in any order:

```dart
  addExpense(title: 'Tea', amount: 20); // Added Tea: ₹20.0
  addExpense(title: 'Gift');            // Added Gift: ₹0.0
```

Leave out `title:` and Dart shows an error, because it is `required`. Leave out `amount:` and it uses the default, 0.

## Step 4. Combine them in main()

```dart
  addExpense(title: 'Laptop bag', amount: addGst(1500));
  print(isOverBudget(addGst(1500), 1600));
```

It prints:

```text
Added Laptop bag: ₹1770.0
true
```

1500 with 18% GST is 1770, which is more than 1600.

## Everything together

```dart
// bin/dart_practice.dart
double addGst(double amount) => amount * 1.18;

bool isOverBudget(double spent, double budget) {
  return spent > budget;
}

void addExpense({required String title, double amount = 0}) {
  print('Added $title: ₹$amount');
}

void main() {
  print(addGst(100));
  print(addGst(250));
  print(addGst(1000));

  addExpense(title: 'Tea', amount: 20);
  addExpense(title: 'Gift');

  addExpense(title: 'Laptop bag', amount: addGst(1500));
  print(isOverBudget(addGst(1500), 1600));
}
```

`addGst(100)` can print `118.0` or a long number like `117.99999999999999` for some amounts. That is how decimals are stored in every language. Use `addGst(100).toStringAsFixed(2)` to print 2 places.

## Quick check from the video

```dart
int square(int n) => n * n;

int twice(int n) {
  return n + n;
}

print(square(3) + twice(4));
```

**Answer:** 17

square(3) returns 9 and twice(4) returns 8. Each call runs first, then 9 + 8 = 17.
