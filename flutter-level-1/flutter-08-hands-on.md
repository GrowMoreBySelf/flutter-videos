# Lesson 8 hands-on: Classes and objects

Pause the video after each step.

1. Write the Expense class
   - fields title, amount, category; constructor with this.
2. Make 4 expense objects in a List
   - `final expenses = [Expense('Tea', 20, 'food'), ...];`
3. Add a method and use it
   - `String label() => '$title: ₹$amount';  print each label`
4. Find classes in your budget app
   - Ctrl + Shift + F  →  search  class   →  read the fields

## Quick check from the video

```dart
class Counter {
  int value = 0;
  void add() => value++;
}

final a = Counter();
final b = Counter();
a.add();  a.add();  b.add();
print('${a.value} ${b.value}');
```

<details><summary>Answer</summary>

2 1

a and b are separate objects. Each has its own value box, so a counts 2 and b counts 1.

</details>
