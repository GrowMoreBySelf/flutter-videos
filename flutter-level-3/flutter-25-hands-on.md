# Lesson 25 hands-on: Errors and loading states

Pause the video after each step.

1. Wrap your fetch in try / on SocketException
   - `throw ApiException('No internet connection')`
2. Add .timeout(const Duration(seconds: 10))
   - `and catch TimeoutException`
3. Replace initState code with FutureBuilder
   - `late Future<Todo> _future = fetchTodo();`
4. Turn off the emulator's internet
   - swipe down, turn off Wi-Fi and mobile data
5. See your error view, turn it on, tap Try again
   - `setState(() => _future = fetchTodo())`

## Quick check from the video

```dart
Widget build(BuildContext context) {
  return FutureBuilder<Todo>(
    future: fetchTodo(),
    builder: ...,
  );
}
```

<details><summary>Answer</summary>

A new future on every build

fetchTodo() is called inside build, so each rebuild starts a new request. Create the future once in the State.

</details>
