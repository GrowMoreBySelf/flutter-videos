# Lesson 3 solutions: Operators and decisions

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Write the budget check

```dart
  double budget = 5000;
  double spent = 6000;

  if (spent > budget) {
    print('Over budget by ${spent - budget}');
  } else if (spent > budget * 0.8) {
    print('Careful: you have used more than 80%');
  } else {
    print('You are fine');
  }
```

## Step 2. Test three values

Change `spent` and run `dart run` each time:

| spent | What prints |
|---|---|
| 6000 | Over budget by 1000.0 |
| 4500 | Careful: you have used more than 80% |
| 1000 | You are fine |

4500 is more than 4000 (80% of 5000), so the middle branch runs. Dart checks the branches from the top and runs only the first one that is true.

## Step 3. Add a switch on category

```dart
  String category = 'rent';

  switch (category) {
    case 'food':
      print('Food: keep it under 6000');
    case 'rent':
      print('Rent: pay by the 5th');
    case 'travel':
      print('Travel: book early');
    default:
      print('Other spending');
  }
```

With `category = 'rent'` it prints `Rent: pay by the 5th`. Try a value like `'gifts'` to see `default` run. In Dart 3 there is no `break` needed after each case.

## Step 4. Use a short if

```dart
  bool isPaid = false;
  print(isPaid ? 'Paid' : 'Due');
```

It prints `Due`. Set `isPaid = true` and it prints `Paid`.

## Everything together

```dart
// bin/dart_practice.dart
void main() {
  double budget = 5000;
  double spent = 6000;

  if (spent > budget) {
    print('Over budget by ${spent - budget}');
  } else if (spent > budget * 0.8) {
    print('Careful: you have used more than 80%');
  } else {
    print('You are fine');
  }

  String category = 'rent';
  switch (category) {
    case 'food':
      print('Food: keep it under 6000');
    case 'rent':
      print('Rent: pay by the 5th');
    case 'travel':
      print('Travel: book early');
    default:
      print('Other spending');
  }

  bool isPaid = false;
  print(isPaid ? 'Paid' : 'Due');
}
```

## Quick check from the video

```dart
int a = 17;
print(a ~/ 5);
print(a % 5);
print(a > 10 && a < 15);
```

**Answer:** 3 / 2 / false

17 ~/ 5 is 3 (5 fits 3 times). 17 % 5 is 2 left over. 17 < 15 is false, so && gives false.
