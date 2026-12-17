# Lesson 5 hands-on: Functions

Pause the video after each step.

1. Write addGst and call it 3 times
   - `double addGst(double amount) => amount * 1.18;`
2. Write a function that returns a bool
   - `bool isOverBudget(double spent, double budget)`
3. Use named parameters
   - `void addExpense({required String title, double amount = 0})`
4. Combine them in main()
   - call addExpense, then print isOverBudget(...)

## Quick check from the video

```dart
int square(int n) => n * n;

int twice(int n) {
  return n + n;
}

print(square(3) + twice(4));
```

<details><summary>Answer</summary>

17

square(3) returns 9 and twice(4) returns 8. Each call runs first, then 9 + 8 = 17.

</details>
