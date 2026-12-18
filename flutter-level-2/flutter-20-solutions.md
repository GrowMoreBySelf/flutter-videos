# Lesson 20 solutions: Themes and styling

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add a seed color

```dart
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
      ),
      home: const HomeScreen(),
    );
```

From one seed color, Flutter makes a full set of matching colors: buttons, app bar, FAB and chips all change together.

## Step 2. Remove one hard-coded color

Find a fixed color in your screens, for example `color: Colors.blue`, and use the theme's color instead:

```dart
            Icon(Icons.savings, color: Theme.of(context).colorScheme.primary),
```

Now it follows the theme, and it changes in dark mode in step 4.

## Step 3. Use a text style

```dart
            Text('₹ 12,400', style: Theme.of(context).textTheme.headlineMedium),
```

## Step 4. Add darkTheme + ThemeMode.system

```dart
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
      ),
      darkTheme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.indigo,
          brightness: Brightness.dark,
        ),
      ),
      themeMode: ThemeMode.system,
      home: const HomeScreen(),
    );
```

## Step 5. Switch the emulator to dark

On the emulator, Settings > Display > Dark theme. Go back to your app: it is dark at once, with no restart. Any color you left hard-coded stays the same and may now be hard to read. Swap those for theme colors, as in step 2.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
      ),
      darkTheme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.indigo,
          brightness: Brightness.dark,
        ),
      ),
      themeMode: ThemeMode.system,
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final scheme = Theme.of(context).colorScheme;
    return Scaffold(
      appBar: AppBar(title: const Text('Budget')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(Icons.savings, size: 48, color: scheme.primary),
            Text('₹ 12,400', style: Theme.of(context).textTheme.headlineMedium),
            FilledButton(onPressed: () {}, child: const Text('Add expense')),
          ],
        ),
      ),
    );
  }
}
```

## Quick check from the video

```dart
MaterialApp(
  theme: lightTheme,
  darkTheme: darkTheme,
  themeMode: ThemeMode.light,
)
```

**Answer:** The light theme

themeMode.light forces light. Only ThemeMode.system follows the phone.
