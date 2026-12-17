# Lesson 17 hands-on: Text input and forms

Pause the video after each step.

1. Add a Note TextField
   - `TextField(decoration: InputDecoration(labelText: 'Note'))`
2. Read it with a controller
   - `final noteCtrl = TextEditingController();  print(noteCtrl.text) on Save`
3. Amount with a number pad
   - `keyboardType: TextInputType.number`
4. Wrap both in a Form
   - `GlobalKey<FormState>, TextFormField, validator`
5. Try to break it
   - save empty, type abc, type -5: each should show an error

## Quick check from the video

```dart
validator: (value) {
  final n = double.tryParse(value ?? '');
  if (n == null) return 'Not a number';
  if (n <= 0) return 'Must be more than 0';
  return null;
}
```

<details><summary>Answer</summary>

'Not a number'

tryParse('abc') gives null, so the first check returns the error. The field shows it in red.

</details>
