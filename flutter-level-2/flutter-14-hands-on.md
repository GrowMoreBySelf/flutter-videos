# Lesson 14 hands-on: Expanded, Stack and spacing

Pause the video after each step.

1. Fix last lesson's overflow
   - `Expanded(child: Container(height: 80, color: ...)) × 3`
2. Give one box flex: 2
   - hot reload and see it take half
3. Make an expense row with Spacer
   - `Text('Lunch'), SizedBox(width: 12), Text('Food'), Spacer(), Text('₹ 250')`
4. Category chips with Wrap
   - `Wrap(spacing: 8, children: [Chip(...), ...]) with 8 chips`
5. A card with a badge
   - `Stack + Positioned(top: 8, right: 8)`

## Quick check from the video

```dart
Row(children: [
  SizedBox(width: 60),
  Expanded(flex: 1, child: a),
  Expanded(flex: 2, child: b),
])
```

<details><summary>Answer</summary>

a = 80,  b = 160

300 − 60 = 240 left. Total flex is 3, so one share is 80. a gets 1 share, b gets 2.

</details>
