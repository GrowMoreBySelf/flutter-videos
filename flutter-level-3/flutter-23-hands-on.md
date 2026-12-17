# Lesson 23 hands-on: Saving data on the phone

Pause the video after each step.

1. Add the plugin, then restart
   - `flutter pub add shared_preferences`
2. Save a monthly budget
   - `prefs.setInt('monthly_budget', 25000)`
3. Load it in initState
   - `getInt('monthly_budget') ?? 20000`
4. Add toJson and fromJson to your model
   - `then save the list with setString + jsonEncode`
5. The real test
   - add an expense, swipe the app away, open it again

## Quick check from the video

```dart
final prefs = await SharedPreferences.getInstance();
final b = prefs.getInt('monthly_budget') ?? 20000;
print(b);
```

<details><summary>Answer</summary>

20000

Nothing is saved yet, so getInt returns null and ?? uses 20000.

</details>
