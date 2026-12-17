# Lesson 6 hands-on: Lists, maps and sets

Pause the video after each step.

1. List your last 6 expenses
   - final amounts = [ ... ];  print the first, last and length
2. Filter and total
   - where(a > 500) for big ones, fold for the total
3. Budget per category
   - a Map like {'food': 5000, ...}; update one value
4. Unique categories
   - `final cats = {'food', 'rent', 'food'};  print(cats);`

## Quick check from the video

```dart
final nums = [5, 10, 15];
nums.add(20);
nums.removeAt(0);
print(nums[1]);
print(nums.length);
```

<details><summary>Answer</summary>

15 / 3

After add: [5, 10, 15, 20]. removeAt(0) removes 5: [10, 15, 20]. Index 1 is 15, and there are 3 items.

</details>
