# Lesson 24 hands-on: Talking to the internet

Pause the video after each step.

1. Add http
   - `flutter pub add http`
2. Open the URL in Chrome first
   - `https://jsonplaceholder.typicode.com/todos/1`
3. Write Todo with fromJson
   - id, title, completed
4. Fetch in initState, show a spinner, then the title
   - `setState(() => todo = t)`
5. Break it on purpose
   - `change /todos/1 to /todoz/1 and print res.statusCode (404)`

## Quick check from the video

```dart
A) inside build()
B) inside initState()
C) inside main() before runApp
```

<details><summary>Answer</summary>

B) initState()

initState runs once. build runs on every rebuild, so A would send many requests.

</details>
