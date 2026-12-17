# Lesson 13 hands-on: Row, Column and Container

Pause the video after each step.

1. Make a Row of three coloured Containers
   - `Container(width: 80, height: 80, color: Colors.orange)`
2. Try every mainAxisAlignment
   - start, center, end, spaceBetween, spaceEvenly: hot reload each
3. Change Row to Column
   - watch them stack; then try crossAxisAlignment
4. Build the expense tile
   - `Container > Row(spaceBetween) > Column + Text`
5. Break it on purpose
   - make the boxes 200 wide; read the overflow error

## Quick check from the video

```dart
Row(
  mainAxisAlignment: ???,
  children: [
    Text('Lunch'),
    Text('₹ 250'),
  ],
)
```

<details><summary>Answer</summary>

MainAxisAlignment.spaceBetween

spaceBetween pushes the first child to the left edge and the last to the right edge. It is a Row, so main = left to right.

</details>
