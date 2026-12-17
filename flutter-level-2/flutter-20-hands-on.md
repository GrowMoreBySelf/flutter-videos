# Lesson 20 hands-on: Themes and styling

Pause the video after each step.

1. Add a seed color
   - `theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo))`
2. Remove one hard-coded color
   - `replace Colors.xxx with Theme.of(context).colorScheme.primary`
3. Use a text style
   - `style: Theme.of(context).textTheme.headlineMedium`
4. Add darkTheme + ThemeMode.system
   - `brightness: Brightness.dark`
5. Switch the emulator to dark
   - Settings > Display > Dark theme, then look at your app

## Quick check from the video

```dart
MaterialApp(
  theme: lightTheme,
  darkTheme: darkTheme,
  themeMode: ThemeMode.light,
)
```

<details><summary>Answer</summary>

The light theme

themeMode.light forces light. Only ThemeMode.system follows the phone.

</details>
