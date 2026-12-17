# Lesson 29 hands-on: Testing

Pause the video after each step.

1. Create test/total_test.dart
   - `test('total adds all amounts', ...)`
2. Run it
   - `flutter test`
3. Break the code on purpose, run again
   - watch it fail with Expected: 70  Actual: ...
4. Write a FakeRepo and test your view model
   - `expect(vm.items.length, 1)`
5. Write one widget test for your add button
   - tap, pump, expect

## Quick check from the video

```dart
await tester.tap(find.byIcon(Icons.add));
expect(find.text('1'), findsOneWidget);  // fails
```

<details><summary>Answer</summary>

Missing pump()

setState marks the widget dirty, but only pump() runs the next frame.

</details>
