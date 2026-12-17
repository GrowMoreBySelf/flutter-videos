# Lesson 2 hands-on: Variables and types

Pause the video after each step.

1. Make the practice project
   - `dart create -t console dart_practice   then   cd dart_practice`
2. Create four variables in main()
   - String item, double amount, int count, bool isPaid
3. Print one sentence about them
   - `print('$count x $item = ${amount * count}');`
4. Break it on purpose
   - make item final, then try item = 'Rent';  read the red error

## Quick check from the video

```dart
var price = 100;
price = price + 50;
print('Total: $price');
print('Double: ${price * 2}');
```

<details><summary>Answer</summary>

Total: 150 / Double: 300

price becomes 150. Then ${price * 2} calculates 300 before printing.

</details>
