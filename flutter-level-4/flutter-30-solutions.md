# Lesson 30 solutions: Debugging and performance

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Set a breakpoint in your load() method

Open the file with your `load()` method (the view model from lesson 28). Click in the margin left of the line number on the first line inside `load()`. A red dot appears. Press F5 to run in debug mode. When the app reaches that line, it pauses and VS Code highlights the line in yellow.

## Step 2. Step with F10 and watch items fill

Press F10 (Step Over) to run one line at a time. Open the Run and Debug panel on the left (Ctrl + Shift + D) and look at Variables:

- Before `items = await _repo.all();` runs, `items` is an empty list.
- After it, `items` shows its length, and you can expand it to see each expense.

F11 steps into a function, Shift + F11 steps out, and F5 carries on to the next breakpoint. Click the red dot again to remove it.

## Step 3. Open DevTools > Inspector

Press Ctrl + Shift + P > **Flutter: Open DevTools** > Widget Inspector. Click **Select Widget Mode**, then tap a widget on the emulator: the tree jumps to it. On the right, the Layout Explorer shows its size and padding, which is the quickest way to see why something doesn't fit.

## Step 4. Run in profile mode, check the frame bars

Stop the app, then in the terminal:

```bash
flutter run --profile
```

Open DevTools > Performance and scroll your list. Each bar is one frame. A smooth app keeps them under 16 ms (60 frames a second). Red bars are slow frames: click one to see what took the time. Debug mode is always slower, so judge speed only in profile mode.

## Step 5. Add const where VS Code suggests it

Look for the blue squiggles that say `Use 'const' with the constructor to improve performance`. Put the cursor on one and press Ctrl + . > Add 'const' modifier. To fix all of them in one go:

```bash
dart fix --apply
```

A `const` widget is built once and reused, so Flutter skips it on every rebuild.

## Quick check from the video

```dart
A) Rewrite the animation
B) Run with --profile and check DevTools
C) Buy a faster phone
```

**Answer:** B) Measure in profile mode

Debug mode is slow on purpose. Measure in profile mode first; fix only what the frame bars show.
