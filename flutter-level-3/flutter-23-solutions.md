# Lesson 23 solutions: Saving data on the phone

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add the plugin, then restart

```bash
flutter pub add shared_preferences
```

Stop the app and press F5. A plugin has Android code, and hot reload only updates Dart code. Without the restart you get `MissingPluginException`.

## Step 2. Save a monthly budget

```dart
import 'package:shared_preferences/shared_preferences.dart';
```

```dart
  Future<void> saveBudget(int value) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setInt('monthly_budget', value);
  }
```

Call `saveBudget(25000)` from a button.

## Step 3. Load it in initState

```dart
  int budget = 20000;

  @override
  void initState() {
    super.initState();
    loadBudget();
  }

  Future<void> loadBudget() async {
    final prefs = await SharedPreferences.getInstance();
    setState(() => budget = prefs.getInt('monthly_budget') ?? 20000);
  }
```

`initState` can't be `async`, so it calls an async method. `?? 20000` is the default for the very first run, when nothing is saved yet.

## Step 4. Add toJson and fromJson to your model

```dart
import 'dart:convert';

class Expense {
  final String title;
  final double amount;

  Expense({required this.title, required this.amount});

  Map<String, dynamic> toJson() => {'title': title, 'amount': amount};

  factory Expense.fromJson(Map<String, dynamic> json) => Expense(
        title: json['title'] as String,
        amount: (json['amount'] as num).toDouble(),
      );
}
```

Save the list as one JSON string, and read it back:

```dart
  Future<void> saveExpenses(List<Expense> list) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('expenses', jsonEncode(list.map((e) => e.toJson()).toList()));
  }

  Future<List<Expense>> loadExpenses() async {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getString('expenses');
    if (raw == null) return [];
    final data = jsonDecode(raw) as List<dynamic>;
    return data.map((e) => Expense.fromJson(e as Map<String, dynamic>)).toList();
  }
```

`(json['amount'] as num).toDouble()` matters: a saved `250.0` can come back as the int `250`.

## Step 5. The real test

Add an expense. Open the emulator's recent apps (the square button, or swipe up and hold), and swipe your app away. Open it again from the app list. The expense and the budget are still there, because they were saved on the phone.

## Everything together

```dart
// lib/main.dart
import 'dart:convert';

import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class Expense {
  final String title;
  final double amount;

  Expense({required this.title, required this.amount});

  Map<String, dynamic> toJson() => {'title': title, 'amount': amount};

  factory Expense.fromJson(Map<String, dynamic> json) => Expense(
        title: json['title'] as String,
        amount: (json['amount'] as num).toDouble(),
      );
}

void main() => runApp(const MaterialApp(home: SavedScreen()));

class SavedScreen extends StatefulWidget {
  const SavedScreen({super.key});

  @override
  State<SavedScreen> createState() => _SavedScreenState();
}

class _SavedScreenState extends State<SavedScreen> {
  int budget = 20000;
  List<Expense> expenses = [];

  @override
  void initState() {
    super.initState();
    load();
  }

  Future<void> load() async {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getString('expenses');
    final data = raw == null ? <dynamic>[] : jsonDecode(raw) as List<dynamic>;
    setState(() {
      budget = prefs.getInt('monthly_budget') ?? 20000;
      expenses = data.map((e) => Expense.fromJson(e as Map<String, dynamic>)).toList();
    });
  }

  Future<void> addExpense() async {
    setState(() => expenses.add(Expense(title: 'Tea', amount: 20)));
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('expenses', jsonEncode(expenses.map((e) => e.toJson()).toList()));
  }

  Future<void> saveBudget() async {
    setState(() => budget = 25000);
    final prefs = await SharedPreferences.getInstance();
    await prefs.setInt('monthly_budget', budget);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Budget: ₹ $budget')),
      body: ListView(
        children: [
          for (final e in expenses) ListTile(title: Text(e.title), trailing: Text('₹ ${e.amount}')),
          TextButton(onPressed: saveBudget, child: const Text('Set budget to ₹ 25000')),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: addExpense,
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

## Quick check from the video

```dart
final prefs = await SharedPreferences.getInstance();
final b = prefs.getInt('monthly_budget') ?? 20000;
print(b);
```

**Answer:** 20000

Nothing is saved yet, so getInt returns null and ?? uses 20000.
