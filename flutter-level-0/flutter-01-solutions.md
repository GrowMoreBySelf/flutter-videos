# Lesson 1 solutions: Your first app

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Create the project

In the VS Code terminal:

```bash
cd Documents
flutter create my_first_app
```

You should see `All done!` at the end. Flutter made a folder called `my_first_app` with a ready counter app inside.

## Step 2. Open it and run it

1. File > Open Folder > `my_first_app`.
2. At the bottom right of VS Code, click the device name and pick the Pixel 9 emulator.
3. Press F5.

The first run takes a minute or two. You should see the blue counter app with a + button.

## Step 3. Change the title and save

In `lib/main.dart`, find the `MaterialApp` and change its title, and the title passed to `MyHomePage`:

```dart
return MaterialApp(
  title: 'My First App',
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
  ),
  home: const MyHomePage(title: 'My First App'),
);
```

Press Ctrl + S. Hot reload runs by itself and the app bar shows **My First App** in about a second.

## Step 4. Tap + then hot restart

Tap + a few times, so the count is, say, 5. Then press Ctrl + Shift + F5 (hot restart). The count goes back to 0.

Hot reload keeps the app's state (the count). Hot restart starts the app again from `main()`, so the state is lost.

## Quick check from the video

```dart
void _incrementCounter() {
  setState(() {
    _counter += 2;   // was _counter++
  });
}
```

**Answer:** Screen still shows 3 / Next tap shows 5

Hot reload keeps the state, so the count stays 3. The new code runs on the next tap: 3 + 2 = 5.
