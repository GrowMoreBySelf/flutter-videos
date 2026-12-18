# Lesson 28 solutions: App architecture

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make lib/data and lib/ui folders

Right-click `lib` > New Folder, make `data` and `ui`. Drag your files in:

```text
lib/
  main.dart
  data/
    expense.dart                     (the Expense class)
    expense_repository.dart          (step 2)
    prefs_expense_repository.dart    (step 3)
  ui/
    expense_view_model.dart          (step 4)
    home_screen.dart
    add_expense_screen.dart
```

When you drag a file in VS Code, it asks to update the imports. Click Yes.

## Step 2. Write an abstract ExpenseRepository

```dart
// lib/data/expense_repository.dart
import 'expense.dart';

abstract class ExpenseRepository {
  Future<List<Expense>> all();
  Future<void> add(Expense e);
}
```

It says what the app can do with expenses, not how they are stored.

## Step 3. Move your storage code into one implementation

```dart
// lib/data/prefs_expense_repository.dart
import 'dart:convert';

import 'package:shared_preferences/shared_preferences.dart';

import 'expense.dart';
import 'expense_repository.dart';

class PrefsExpenseRepository implements ExpenseRepository {
  static const _key = 'expenses';

  @override
  Future<List<Expense>> all() async {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getString(_key);
    if (raw == null) return [];
    return (jsonDecode(raw) as List<dynamic>)
        .map((e) => Expense.fromJson(e as Map<String, dynamic>))
        .toList();
  }

  @override
  Future<void> add(Expense e) async {
    final list = await all()..add(e);
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(_key, jsonEncode(list.map((x) => x.toJson()).toList()));
  }
}
```

All the SharedPreferences code from lesson 23 now lives here, and nowhere else.

## Step 4. Pass it into your view model

```dart
// lib/ui/expense_view_model.dart
import 'package:flutter/foundation.dart';

import '../data/expense.dart';
import '../data/expense_repository.dart';

class ExpenseViewModel extends ChangeNotifier {
  ExpenseViewModel(this._repo);

  final ExpenseRepository _repo;
  List<Expense> items = [];

  double get total => items.fold(0, (sum, e) => sum + e.amount);

  Future<void> load() async {
    items = await _repo.all();
    notifyListeners();
  }

  Future<void> add(Expense e) async {
    await _repo.add(e);
    await load();
  }
}
```

In `main.dart`, choose the implementation in one place:

```dart
    ChangeNotifierProvider(
      create: (_) => ExpenseViewModel(PrefsExpenseRepository())..load(),
      child: const MyApp(),
    ),
```

To switch to Firebase in lesson 31, you change only this line.

## Step 5. Check: no SQL or http in any widget

Press Ctrl + Shift + F. In "files to include", type `lib/ui`. Search for `http.`, then `db.`, then `SharedPreferences`. You should find nothing. If something turns up, move that code into a repository in `lib/data`.

## Quick check from the video

```dart
A) Every screen
B) The view models
C) Only a new repository class, and one line in main.dart
```

**Answer:** C) A new repository

Screens and view models only know the abstract ExpenseRepository. Swap the implementation in main.
