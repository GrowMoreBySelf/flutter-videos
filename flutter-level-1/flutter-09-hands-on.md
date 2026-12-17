# Lesson 9 hands-on: Constructors and inheritance

Pause the video after each step.

1. Switch Expense to named parameters
   - `Expense({required this.title, required this.amount, this.category = 'other'})`
2. Add a named constructor
   - `Expense.tea() : title = 'Tea', amount = 20, category = 'food';`
3. Write Payment and UpiPayment
   - extends, super.amount, @override describe()
4. Read your budget app's widgets
   - find  extends StatelessWidget  and  extends StatefulWidget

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

<details><summary>Answer</summary>

B + A

B's hi() replaces A's. Inside it, super.hi() still calls the parent's version, which returns 'A'.

</details>
