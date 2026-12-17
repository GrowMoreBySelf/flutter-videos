# Lesson 28 hands-on: App architecture

Pause the video after each step.

1. Make lib/data and lib/ui folders
   - move files in; VS Code fixes the imports
2. Write an abstract ExpenseRepository
   - `Future<List<Expense>> all();  Future<void> add(Expense e);`
3. Move your storage code into one implementation
   - `class PrefsExpenseRepository implements ExpenseRepository`
4. Pass it into your view model
   - `ExpenseViewModel(this._repo)`
5. Check: no SQL or http in any widget
   - search the ui folder for 'http.' and 'db.'

## Quick check from the video

```dart
A) Every screen
B) The view models
C) Only a new repository class, and one line in main.dart
```

<details><summary>Answer</summary>

C) A new repository

Screens and view models only know the abstract ExpenseRepository. Swap the implementation in main.

</details>
