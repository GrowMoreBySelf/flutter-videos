# Lesson 12 hands-on: StatefulWidget and setState

Pause the video after each step.

1. Make a StatefulWidget
   - new file lib/tea_counter.dart, type stf, name it TeaCounter
2. Add state and a button
   - `int cups = 0;   onPressed: () => setState(() => cups++)`
3. Show it on the home screen
   - `body: const Center(child: TeaCounter()),`
4. Break it, then fix it
   - remove setState, tap, see nothing change; put it back
5. Add a Reset button and initState
   - `setState(() => cups = 0);   print('started') in initState`

## Quick check from the video

```dart
int count = 0;

onPressed: () {
  count += 2;
  setState(() {});
},

Text('Count: $count')
```

<details><summary>Answer</summary>

Count: 6

Each tap adds 2 and then calls setState, so build runs again. It works, but experts put the change inside setState.

</details>
