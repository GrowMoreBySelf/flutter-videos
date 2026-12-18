# Lesson 24 solutions: Talking to the internet

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add http

```bash
flutter pub add http
```

Android apps need the internet permission. Debug builds have it already. For a release build, check that `android/app/src/main/AndroidManifest.xml` has this line above `<application`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## Step 2. Open the URL in Chrome first

Open `https://jsonplaceholder.typicode.com/todos/1` in Chrome. You see:

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

Look at the field names and types before you write any code: `id` is a number, `title` is text and `completed` is true or false.

## Step 3. Write Todo with fromJson

```dart
class Todo {
  final int id;
  final String title;
  final bool completed;

  Todo({required this.id, required this.title, required this.completed});

  factory Todo.fromJson(Map<String, dynamic> json) => Todo(
        id: json['id'] as int,
        title: json['title'] as String,
        completed: json['completed'] as bool,
      );
}
```

## Step 4. Fetch in initState, show a spinner, then the title

```dart
  Todo? todo;

  @override
  void initState() {
    super.initState();
    load();
  }

  Future<void> load() async {
    final res = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/todos/1'));
    print(res.statusCode);
    final t = Todo.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
    setState(() => todo = t);
  }
```

```dart
      body: Center(
        child: todo == null
            ? const CircularProgressIndicator()
            : Text(todo!.title, style: const TextStyle(fontSize: 22)),
      ),
```

The spinner shows for a moment, then `delectus aut autem`. The console prints `200`.

## Step 5. Break it on purpose

Change the URL to `/todoz/1` and hot restart. The console prints `404`, and the app fails on `jsonDecode`, because the body is not a todo. Real code checks the status first:

```dart
    if (res.statusCode != 200) {
      throw Exception('Server said ${res.statusCode}');
    }
```

Lesson 25 shows that error on the screen instead of crashing.

## Everything together

```dart
// lib/main.dart
import 'dart:convert';

import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

class Todo {
  final int id;
  final String title;
  final bool completed;

  Todo({required this.id, required this.title, required this.completed});

  factory Todo.fromJson(Map<String, dynamic> json) => Todo(
        id: json['id'] as int,
        title: json['title'] as String,
        completed: json['completed'] as bool,
      );
}

void main() => runApp(const MaterialApp(home: TodoScreen()));

class TodoScreen extends StatefulWidget {
  const TodoScreen({super.key});

  @override
  State<TodoScreen> createState() => _TodoScreenState();
}

class _TodoScreenState extends State<TodoScreen> {
  Todo? todo;

  @override
  void initState() {
    super.initState();
    load();
  }

  Future<void> load() async {
    final res = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/todos/1'));
    print(res.statusCode);
    if (res.statusCode != 200) {
      throw Exception('Server said ${res.statusCode}');
    }
    final t = Todo.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
    setState(() => todo = t);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Todo')),
      body: Center(
        child: todo == null
            ? const CircularProgressIndicator()
            : Text(todo!.title, style: const TextStyle(fontSize: 22)),
      ),
    );
  }
}
```

## Quick check from the video

```dart
A) inside build()
B) inside initState()
C) inside main() before runApp
```

**Answer:** B) initState()

initState runs once. build runs on every rebuild, so A would send many requests.
