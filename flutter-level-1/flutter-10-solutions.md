# Lesson 10 solutions: Async code

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Write fetchBalance()

```dart
Future<double> fetchBalance() async {
  await Future.delayed(const Duration(seconds: 2));
  return 5000.0;
}
```

The function returns a `Future<double>`: a double that arrives later, after 2 seconds.

## Step 2. Make main async and await it

```dart
void main() async {
  print('Loading balance...');
  final balance = await fetchBalance();
  print('Balance: ₹$balance');
}
```

`Loading balance...` prints at once. After a 2-second pause, `Balance: ₹5000.0` prints. `await` only works inside a function marked `async`.

## Step 3. Predict the order puzzle

```dart
void main() {
  print('1. Start');
  Future.delayed(const Duration(seconds: 1), () => print('3. Data arrived'));
  print('2. Keep going');
}
```

It prints:

```text
1. Start
2. Keep going
3. Data arrived
```

Dart does not wait for a Future unless you `await` it. It starts the timer, moves on to line 2 at once, and runs the delayed job one second later.

## Step 4. Throw an error and catch it

```dart
Future<double> fetchBalance() async {
  await Future.delayed(const Duration(seconds: 2));
  throw Exception('No internet');
}

void main() async {
  try {
    final balance = await fetchBalance();
    print('Balance: ₹$balance');
  } catch (e) {
    print('Could not load: $e');
  }
}
```

After 2 seconds it prints `Could not load: Exception: No internet`. Without the `try` / `catch`, the program would crash with that error.

## Everything together

```dart
// bin/dart_practice.dart
Future<double> fetchBalance({bool online = true}) async {
  await Future.delayed(const Duration(seconds: 2));
  if (!online) throw Exception('No internet');
  return 5000.0;
}

void main() async {
  print('Loading balance...');
  final balance = await fetchBalance();
  print('Balance: ₹$balance');

  print('1. Start');
  Future.delayed(const Duration(seconds: 1), () => print('3. Data arrived'));
  print('2. Keep going');
  await Future.delayed(const Duration(seconds: 2));

  try {
    await fetchBalance(online: false);
  } catch (e) {
    print('Could not load: $e');
  }
}
```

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

**Answer:** A  C  B  D

Creating the Future does not wait, so C prints right after A. await f waits for B. D comes last.
