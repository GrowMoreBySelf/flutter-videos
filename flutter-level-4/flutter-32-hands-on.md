# Lesson 32 hands-on: Native phone features

Pause the video after each step.

1. Add image_picker
   - `flutter pub add image_picker`
2. Add a 'Photo' button to your add-expense screen
   - `pickImage(source: ImageSource.camera)`
3. Test 'Don't allow' on the emulator
   - Settings > Apps > Budget > Permissions
4. Build the battery channel
   - `MethodChannel('budget/battery')`
5. Stop and run again after Kotlin changes
   - hot reload is Dart only

## Quick check from the video

```dart
A) The channel name is wrong
B) Hot reload only reloads Dart; Kotlin needs a full rebuild
C) Android caches the battery level
```

<details><summary>Answer</summary>

B) Rebuild for native code

Hot reload swaps Dart code in the VM. Kotlin is compiled into the APK, so stop and run again.

</details>
