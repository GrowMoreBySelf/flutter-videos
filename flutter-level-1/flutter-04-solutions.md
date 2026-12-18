# Lesson 4 solutions: Loops

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Print a times table

```dart
  for (int i = 1; i <= 10; i++) {
    print('7 x $i = ${7 * i}');
  }
```

It prints 10 lines, from `7 x 1 = 7` to `7 x 10 = 70`.

## Step 2. Add up your expenses

```dart
  final amounts = [250.0, 1200.0, 80.0, 6500.0, 450.0];
  double total = 0;
  for (final a in amounts) {
    total += a;
  }
  print('Total: $total');
```

It prints `Total: 8480.0`.

## Step 3. Savings goal with while

```dart
  double saved = 0;
  int months = 0;
  while (saved < 50000) {
    saved += 7500;
    months++;
  }
  print('$months months, saved $saved');
```

It prints `7 months, saved 52500.0`. After 6 months you have 45000, which is not enough yet, so a 7th month is needed.

## Step 4. Skip and stop

```dart
  for (final a in amounts) {
    if (a < 100) continue; // skip small amounts
    if (a > 5000) {
      print('Big one: $a, stopping');
      break; // leave the loop
    }
    print('Checking $a');
  }
```

With the list above it prints:

```text
Checking 250.0
Checking 1200.0
Big one: 6500.0, stopping
```

80 is skipped by `continue`. The loop stops at 6500, so 450 is never checked.

## Everything together

```dart
// bin/dart_practice.dart
void main() {
  for (int i = 1; i <= 10; i++) {
    print('7 x $i = ${7 * i}');
  }

  final amounts = [250.0, 1200.0, 80.0, 6500.0, 450.0];
  double total = 0;
  for (final a in amounts) {
    total += a;
  }
  print('Total: $total');

  double saved = 0;
  int months = 0;
  while (saved < 50000) {
    saved += 7500;
    months++;
  }
  print('$months months, saved $saved');

  for (final a in amounts) {
    if (a < 100) continue;
    if (a > 5000) {
      print('Big one: $a, stopping');
      break;
    }
    print('Checking $a');
  }
}
```

## Quick check from the video

```dart
int count = 0;
for (int i = 0; i < 10; i += 3) {
  count++;
}
print(count);
```

**Answer:** 4

i takes the values 0, 3, 6 and 9. Next it would be 12, and 12 < 10 is false. So 4 rounds.
