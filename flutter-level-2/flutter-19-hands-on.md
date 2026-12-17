# Lesson 19 hands-on: Moving between screens

Pause the video after each step.

1. Make a DetailsScreen
   - new file lib/details_screen.dart with a Scaffold and AppBar
2. Push it on tap
   - `onTap: () => Navigator.push(context, MaterialPageRoute(builder: (_) => DetailsScreen()))`
3. Pass the expense name in
   - `const DetailsScreen({super.key, required this.name});`
4. Return a value
   - `Navigator.pop(context, 'saved');   final r = await Navigator.push(...)`
5. Press Android back with nothing typed
   - print the result: null

## Quick check from the video

```dart
// start on Home
Navigator.push(context, ... ListScreen());
Navigator.push(context, ... DetailsScreen());
Navigator.push(context, ... EditScreen());
Navigator.pop(context);
Navigator.pop(context);
```

<details><summary>Answer</summary>

ListScreen

The stack is Home, List, Details, Edit. Two pops remove Edit and Details, so List is on top.

</details>
