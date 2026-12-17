# Lesson 4 hands-on: Loops

Pause the video after each step.

1. Print a times table
   - `for (int i = 1; i <= 10; i++) print('7 x $i = ${7 * i}');`
2. Add up your expenses
   - a list of 5 amounts, for-in, then print the total
3. Savings goal with while
   - how many months to save 50000 at 7500 a month?
4. Skip and stop
   - skip amounts under 100 with continue; stop above 5000 with break

## Quick check from the video

```dart
int count = 0;
for (int i = 0; i < 10; i += 3) {
  count++;
}
print(count);
```

<details><summary>Answer</summary>

4

i takes the values 0, 3, 6 and 9. Next it would be 12, and 12 < 10 is false. So 4 rounds.

</details>
