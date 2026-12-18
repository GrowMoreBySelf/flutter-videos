# Lesson 6 solutions: Lists, maps and sets

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. List your last 6 expenses

```dart
  final amounts = [120.0, 850.0, 45.0, 2300.0, 600.0, 90.0];
  print(amounts.first);  // 120.0
  print(amounts.last);   // 90.0
  print(amounts.length); // 6
```

## Step 2. Filter and total

```dart
  final big = amounts.where((a) => a > 500).toList();
  print(big); // [850.0, 2300.0, 600.0]

  final total = amounts.fold<double>(0, (sum, a) => sum + a);
  print(total); // 4005.0
```

`where` keeps the items for which the test is true. `fold` starts at 0 and adds each item to the running sum.

## Step 3. Budget per category

```dart
  final budget = {'food': 5000, 'rent': 15000, 'travel': 2000};
  budget['food'] = 6000;     // change one value
  budget['fun'] = 1000;      // add a new key
  print(budget['food']);     // 6000
  print(budget);             // {food: 6000, rent: 15000, travel: 2000, fun: 1000}
```

## Step 4. Unique categories

```dart
  final cats = {'food', 'rent', 'food'};
  print(cats); // {food, rent}
```

A Set keeps each value once, so the second `'food'` disappears.

## Everything together

```dart
// bin/dart_practice.dart
void main() {
  final amounts = [120.0, 850.0, 45.0, 2300.0, 600.0, 90.0];
  print(amounts.first);
  print(amounts.last);
  print(amounts.length);

  final big = amounts.where((a) => a > 500).toList();
  print(big);
  final total = amounts.fold<double>(0, (sum, a) => sum + a);
  print(total);

  final budget = {'food': 5000, 'rent': 15000, 'travel': 2000};
  budget['food'] = 6000;
  budget['fun'] = 1000;
  print(budget['food']);
  print(budget);

  final cats = {'food', 'rent', 'food'};
  print(cats);
}
```

## Quick check from the video

```dart
final nums = [5, 10, 15];
nums.add(20);
nums.removeAt(0);
print(nums[1]);
print(nums.length);
```

**Answer:** 15 / 3

After add: [5, 10, 15, 20]. removeAt(0) removes 5: [10, 15, 20]. Index 1 is 15, and there are 3 items.
