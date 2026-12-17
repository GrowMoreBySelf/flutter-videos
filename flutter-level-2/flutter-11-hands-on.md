# Lesson 11 hands-on: Everything is a widget

Pause the video after each step.

1. Open my_first_app from lesson 1
   - `code my_first_app   or   File > Open Folder`
2. Replace the body of the Scaffold
   - `body: Column(children: [Text('Spent this month'), Text('₹ 12,450')]),`
3. Add a Row of 3 icons and a button
   - `Row(children: [Icon(Icons.home), Icon(Icons.bolt), Icon(Icons.shopping_cart)])`
4. Open the Widget Inspector
   - F5 to run, then Ctrl + Shift + P > Flutter: Open DevTools > Widget Inspector

## Quick check from the video

```dart
Center(
  child: Padding(
    padding: EdgeInsets.all(16),
    child: Text('Hello'),
  ),
)
```

<details><summary>Answer</summary>

3

Center, Padding and Text. EdgeInsets is not a widget. It is just a value that says how much space.

</details>
