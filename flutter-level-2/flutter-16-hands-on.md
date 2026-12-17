# Lesson 16 hands-on: Buttons and taps

Pause the video after each step.

1. Add all four buttons
   - FilledButton, ElevatedButton, OutlinedButton, TextButton in a Column
2. Make Save print a message
   - `onPressed: () => print('Saved')   (no brackets on a named function!)`
3. Add a FAB that adds 1 expense
   - `floatingActionButton: FloatingActionButton(onPressed: add, ...)`
4. Show a SnackBar with UNDO
   - `ScaffoldMessenger.of(context).showSnackBar(...)`
5. Long-press a row
   - `wrap a Text in GestureDetector(onLongPress: ...)`

## Quick check from the video

```dart
void save() => print('Saved!');

FilledButton(
  onPressed: save(),
  child: Text('Save'),
)
```

<details><summary>Answer</summary>

During build, not on tap

save() has brackets, so it runs while the screen is built. Write onPressed: save to run it on tap.

</details>
