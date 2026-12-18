# Lesson 25 solutions: Errors and loading states

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Wrap your fetch in try / on SocketException

```dart
class ApiException implements Exception {
  ApiException(this.message);
  final String message;

  @override
  String toString() => message;
}
```

```dart
Future<Todo> fetchTodo() async {
  try {
    final res = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/todos/1'));
    if (res.statusCode != 200) throw ApiException('Server error ${res.statusCode}');
    return Todo.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  } on SocketException {
    throw ApiException('No internet connection');
  }
}
```

`SocketException` comes from `dart:io`. It is what you get when the phone has no network.

## Step 2. Add .timeout

```dart
    final res = await http
        .get(Uri.parse('https://jsonplaceholder.typicode.com/todos/1'))
        .timeout(const Duration(seconds: 10));
```

and catch it next to the SocketException:

```dart
  } on TimeoutException {
    throw ApiException('The server is taking too long');
  }
```

`TimeoutException` comes from `dart:async`.

## Step 3. Replace initState code with FutureBuilder

```dart
  late Future<Todo> _future = fetchTodo();
```

```dart
      body: FutureBuilder<Todo>(
        future: _future,
        builder: (context, snap) {
          if (snap.connectionState != ConnectionState.done) {
            return const Center(child: CircularProgressIndicator());
          }
          if (snap.hasError) {
            return ErrorView(
              message: '${snap.error}',
              onRetry: () => setState(() => _future = fetchTodo()),
            );
          }
          return Center(child: Text(snap.data!.title));
        },
      ),
```

Keep the Future in a field. Writing `future: fetchTodo()` inside `build` would start a new request on every rebuild.

## Step 4. Turn off the emulator's internet

Swipe down from the top of the emulator twice, and turn off Wi-Fi and Mobile data (or turn on Airplane mode). Hot restart the app.

## Step 5. See your error view, turn it on, tap Try again

You should see `No internet connection` and a Try again button, not a crash. Turn the internet back on and tap Try again: the spinner shows, then the title.

## Everything together

```dart
// lib/main.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

class Todo {
  final int id;
  final String title;

  Todo({required this.id, required this.title});

  factory Todo.fromJson(Map<String, dynamic> json) =>
      Todo(id: json['id'] as int, title: json['title'] as String);
}

class ApiException implements Exception {
  ApiException(this.message);
  final String message;

  @override
  String toString() => message;
}

Future<Todo> fetchTodo() async {
  try {
    final res = await http
        .get(Uri.parse('https://jsonplaceholder.typicode.com/todos/1'))
        .timeout(const Duration(seconds: 10));
    if (res.statusCode != 200) throw ApiException('Server error ${res.statusCode}');
    return Todo.fromJson(jsonDecode(res.body) as Map<String, dynamic>);
  } on SocketException {
    throw ApiException('No internet connection');
  } on TimeoutException {
    throw ApiException('The server is taking too long');
  }
}

void main() => runApp(const MaterialApp(home: TodoScreen()));

class TodoScreen extends StatefulWidget {
  const TodoScreen({super.key});

  @override
  State<TodoScreen> createState() => _TodoScreenState();
}

class _TodoScreenState extends State<TodoScreen> {
  late Future<Todo> _future = fetchTodo();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Todo')),
      body: FutureBuilder<Todo>(
        future: _future,
        builder: (context, snap) {
          if (snap.connectionState != ConnectionState.done) {
            return const Center(child: CircularProgressIndicator());
          }
          if (snap.hasError) {
            return ErrorView(
              message: '${snap.error}',
              onRetry: () => setState(() => _future = fetchTodo()),
            );
          }
          return Center(child: Text(snap.data!.title, style: const TextStyle(fontSize: 22)));
        },
      ),
    );
  }
}

class ErrorView extends StatelessWidget {
  const ErrorView({super.key, required this.message, required this.onRetry});

  final String message;
  final VoidCallback onRetry;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          const Icon(Icons.wifi_off, size: 48),
          Text(message),
          const SizedBox(height: 12),
          FilledButton(onPressed: onRetry, child: const Text('Try again')),
        ],
      ),
    );
  }
}
```

## Quick check from the video

```dart
Widget build(BuildContext context) {
  return FutureBuilder<Todo>(
    future: fetchTodo(),
    builder: ...,
  );
}
```

**Answer:** A new future on every build

fetchTodo() is called inside build, so each rebuild starts a new request. Create the future once in the State.
