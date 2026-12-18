# Lesson 27 solutions: Responsive layouts

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Print your screen size

In any `build` method:

```dart
    print(MediaQuery.sizeOf(context));
```

On a Pixel 9 in portrait it prints about `Size(411.4, 923.4)`. These are logical pixels, not the screen's real dots, so the same layout looks the same size on every phone.

## Step 2. Wrap your body in SafeArea

```dart
      body: SafeArea(
        child: ListView(...),
      ),
```

SafeArea adds padding so nothing sits under the status bar, the camera cut-out or the gesture bar at the bottom.

## Step 3. Add a LayoutBuilder with a 600 breakpoint

```dart
      body: SafeArea(
        child: LayoutBuilder(
          builder: (context, constraints) {
            if (constraints.maxWidth < 600) {
              return const ExpenseListView();
            }
            return const Row(
              children: [
                SizedBox(width: 320, child: ExpenseListView()),
                VerticalDivider(width: 1),
                Expanded(child: Center(child: Text('Pick an expense to see it here'))),
              ],
            );
          },
        ),
      ),
```

Narrower than 600: just the list. Wider: the list on the left and a details area on the right.

## Step 4. Rotate the emulator

Use the rotate button in the emulator's side toolbar. In landscape the Pixel 9 is about 923 wide, so the two-pane layout appears. Rotate back and it goes back to the list. If the app does not rotate, turn on Auto-rotate in the emulator's quick settings.

## Step 5. Set the biggest font size

On the emulator, Settings > Display > Font size (on some versions, Display size and text), and drag to the largest. Go back to your app and look for text that is cut off or rows that overflow. Common fixes:

- Let long text wrap or shorten it: `Text(title, maxLines: 2, overflow: TextOverflow.ellipsis)`.
- Use `Expanded` for the text in a Row, so it gets the space that is left.
- Don't give a text box a fixed `height`.

Set the font size back when you are done.

## Everything together

```dart
// lib/main.dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: HomeScreen()));

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    print(MediaQuery.sizeOf(context));
    return Scaffold(
      appBar: AppBar(title: const Text('Expenses')),
      body: SafeArea(
        child: LayoutBuilder(
          builder: (context, constraints) {
            if (constraints.maxWidth < 600) {
              return const ExpenseListView();
            }
            return const Row(
              children: [
                SizedBox(width: 320, child: ExpenseListView()),
                VerticalDivider(width: 1),
                Expanded(child: Center(child: Text('Pick an expense to see it here'))),
              ],
            );
          },
        ),
      ),
    );
  }
}

class ExpenseListView extends StatelessWidget {
  const ExpenseListView({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      children: const [
        ListTile(
          title: Text('Lunch with the whole team after the long review meeting',
              maxLines: 2, overflow: TextOverflow.ellipsis),
          trailing: Text('₹ 1,250'),
        ),
        ListTile(title: Text('Bus pass'), trailing: Text('₹ 600')),
      ],
    );
  }
}
```

## Quick check from the video

```dart
LayoutBuilder(builder: (context, c) {
  return c.maxWidth < 600
      ? const PhoneLayout()
      : const TabletLayout();
})
```

**Answer:** TabletLayout

800 is not less than 600, so the second branch runs.
