# Lesson 22 hands-on: State management with Provider

Pause the video after each step.

1. Add the package
   - `flutter pub add provider`
2. Make a model
   - `class ExpenseModel extends ChangeNotifier { ... notifyListeners(); }`
3. Provide it in main()
   - `ChangeNotifierProvider(create: (_) => ExpenseModel(), child: MyApp())`
4. Show the total with watch
   - `context.watch<ExpenseModel>().total`
5. Add with read, on another screen
   - `context.read<ExpenseModel>().add(...)`

## Quick check from the video

```dart
void add(Expense e) {
  _items.add(e);
}

// total card
context.watch<ExpenseModel>().total
```

<details><summary>Answer</summary>

notifyListeners() is missing

The data changed, but nobody was told. Add notifyListeners() after _items.add(e).

</details>
