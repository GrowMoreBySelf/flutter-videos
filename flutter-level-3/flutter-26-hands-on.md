# Lesson 26 hands-on: Animations

Pause the video after each step.

1. Animate a box
   - `AnimatedContainer(duration: ..., width: big ? 300 : 120)`
2. Try three curves
   - `Curves.easeOut, Curves.bounceOut, Curves.elasticOut`
3. Cross-fade your total
   - `AnimatedSwitcher(child: Text('₹ $total', key: ValueKey(total)))`
4. Add a Hero
   - same tag on the list avatar and the details avatar
5. Slow it down to study it
   - DevTools > Slow animations, or timeDilation = 5

## Quick check from the video

```dart
A) AnimationController + ScaleTransition
B) AnimatedContainer + setState
C) Hero
```

<details><summary>Answer</summary>

B) AnimatedContainer

A one-off change to a value is the job for implicit animations. Controllers are for repeating or fully controlled motion.

</details>
