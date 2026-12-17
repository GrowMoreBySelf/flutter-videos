# Lesson 27 hands-on: Responsive layouts

Pause the video after each step.

1. Print your screen size
   - `print(MediaQuery.sizeOf(context));`
2. Wrap your body in SafeArea
   - `SafeArea(child: ...)`
3. Add a LayoutBuilder with a 600 breakpoint
   - `maxWidth < 600 ? list : Row(list + details)`
4. Rotate the emulator
   - the rotate button on the emulator's side toolbar
5. Set the biggest font size
   - Settings > Display > Font size. Fix anything that breaks.

## Quick check from the video

```dart
LayoutBuilder(builder: (context, c) {
  return c.maxWidth < 600
      ? const PhoneLayout()
      : const TabletLayout();
})
```

<details><summary>Answer</summary>

TabletLayout

800 is not less than 600, so the second branch runs.

</details>
