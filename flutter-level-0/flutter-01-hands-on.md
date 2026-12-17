# Lesson 1 hands-on: Your first app

Pause the video after each step.

1. Create the project
   - `cd Documents   then   flutter create my_first_app`
2. Open it and run it
   - File > Open Folder > my_first_app, pick the Pixel 9, press F5
3. Change the title and save
   - `title: 'My First App'   then  Ctrl + S`
4. Tap + then hot restart
   - Ctrl + Shift + F5: the count goes back to 0

## Quick check from the video

```dart
void _incrementCounter() {
  setState(() {
    _counter += 2;   // was _counter++
  });
}
```

<details><summary>Answer</summary>

Screen still shows 3 / Next tap shows 5

Hot reload keeps the state, so the count stays 3. The new code runs on the next tap: 3 + 2 = 5.

</details>
