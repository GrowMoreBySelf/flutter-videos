# Lesson 30 hands-on: Debugging and performance

Pause the video after each step.

1. Set a breakpoint in your load() method
   - click the margin, then press F5
2. Step with F10 and watch items fill
   - Variables panel on the left
3. Open DevTools > Inspector
   - `Flutter: Open DevTools`
4. Run in profile mode, check the frame bars
   - `flutter run --profile`
5. Add const where VS Code suggests it
   - look for the blue squiggles

## Quick check from the video

```dart
A) Rewrite the animation
B) Run with --profile and check DevTools
C) Buy a faster phone
```

<details><summary>Answer</summary>

B) Measure in profile mode

Debug mode is slow on purpose. Measure in profile mode first; fix only what the frame bars show.

</details>
