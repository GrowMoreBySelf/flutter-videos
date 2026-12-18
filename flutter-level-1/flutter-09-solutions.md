# Lesson 9 solutions: Constructors and inheritance

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Switch Expense to named parameters

```dart
class Expense {
  final String title;
  final double amount;
  final String category;

  Expense({required this.title, required this.amount, this.category = 'other'});
}
```

Now you create one with names, and `category` can be left out:

```dart
  final gift = Expense(title: 'Gift', amount: 500);
  print(gift.category); // other
```

## Step 2. Add a named constructor

Inside the class:

```dart
  Expense.tea()
      : title = 'Tea',
        amount = 20,
        category = 'food';
```

```dart
  final t = Expense.tea();
  print('${t.title} ${t.amount} ${t.category}'); // Tea 20.0 food
```

The part after `:` is the initializer list. It sets the final fields before the object is ready.

## Step 3. Write Payment and UpiPayment

```dart
class Payment {
  final double amount;
  Payment(this.amount);

  String describe() => 'Paid ₹$amount';
}

class UpiPayment extends Payment {
  final String upiId;
  UpiPayment(super.amount, this.upiId);

  @override
  String describe() => '${super.describe()} by UPI ($upiId)';
}
```

```dart
  print(Payment(100).describe());               // Paid ₹100.0
  print(UpiPayment(100, 'ravi@upi').describe()); // Paid ₹100.0 by UPI (ravi@upi)
```

`super.amount` passes the amount to Payment's constructor. `@override` replaces `describe()`, and `super.describe()` still calls the parent's version.

## Step 4. Read your budget app's widgets

In your budget app, press Ctrl + Shift + F and search for `extends StatelessWidget`, then `extends StatefulWidget`. Every screen and widget is a class that extends one of these two. A StatelessWidget only draws. A StatefulWidget has data that changes on screen (lesson 12).

## Everything together

```dart
// bin/dart_practice.dart
class Expense {
  final String title;
  final double amount;
  final String category;

  Expense({required this.title, required this.amount, this.category = 'other'});

  Expense.tea()
      : title = 'Tea',
        amount = 20,
        category = 'food';
}

class Payment {
  final double amount;
  Payment(this.amount);

  String describe() => 'Paid ₹$amount';
}

class UpiPayment extends Payment {
  final String upiId;
  UpiPayment(super.amount, this.upiId);

  @override
  String describe() => '${super.describe()} by UPI ($upiId)';
}

void main() {
  final gift = Expense(title: 'Gift', amount: 500);
  print(gift.category);
  final t = Expense.tea();
  print('${t.title} ${t.amount} ${t.category}');

  print(Payment(100).describe());
  print(UpiPayment(100, 'ravi@upi').describe());
}
```

## Quick check from the video

```dart
class A {
  String hi() => 'A';
}

class B extends A {
  @override
  String hi() => 'B + ${super.hi()}';
}

print(B().hi());
```

**Answer:** B + A

B's hi() replaces A's. Inside it, super.hi() still calls the parent's version, which returns 'A'.
