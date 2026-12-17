# Lesson 10 hands-on: Async code

Pause the video after each step.

1. Write fetchBalance()
   - `Future<double> fetchBalance() async { await Future.delayed(...); return 5000.0; }`
2. Make main async and await it
   - `void main() async { ... await fetchBalance(); }`
3. Predict the order puzzle
   - copy the 1-2-3 example, predict, then dart run
4. Throw an error and catch it
   - `throw Exception('No internet');  inside fetchBalance, then try / catch`

## Quick check from the video

```dart
void main() async {
  print('A');
  final f = Future.delayed(
      Duration(seconds: 1), () => 'B');
  print('C');
  print(await f);
  print('D');
}
```

<details><summary>Answer</summary>

A  C  B  D

Creating the Future does not wait, so C prints right after A. await f waits for B. D comes last.

</details>
