# Lesson 32 solutions: Native phone features

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Add image_picker

```bash
flutter pub add image_picker
```

Then stop the app and press F5, because it is a plugin with Android code.

## Step 2. Add a 'Photo' button to your add-expense screen

```dart
import 'dart:io';

import 'package:image_picker/image_picker.dart';
```

```dart
  File? photo;

  Future<void> takePhoto() async {
    final picked = await ImagePicker().pickImage(
      source: ImageSource.camera,
      maxWidth: 1200,
    );
    if (picked == null) return; // the user cancelled
    setState(() => photo = File(picked.path));
  }
```

```dart
          OutlinedButton.icon(
            onPressed: takePhoto,
            icon: const Icon(Icons.photo_camera),
            label: const Text('Photo'),
          ),
          if (photo != null) Image.file(photo!, height: 160),
```

The emulator has a pretend camera that shows a moving scene: take a picture and it appears under the button.

## Step 3. Test 'Don't allow' on the emulator

On the emulator, Settings > Apps > your app > Permissions > Camera > **Don't allow**. Tap Photo again. Your app must not crash: `pickImage` either returns `null` or throws a `PlatformException`. Catch it and explain:

```dart
    try {
      final picked = await ImagePicker().pickImage(source: ImageSource.camera);
      if (picked == null) return;
      setState(() => photo = File(picked.path));
    } on PlatformException {
      if (!mounted) return;
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Allow the camera in Settings to add a photo')),
      );
    }
```

`PlatformException` comes from `package:flutter/services.dart`. Set the permission back to Allow when you are done.

## Step 4. Build the battery channel

Dart side:

```dart
import 'package:flutter/services.dart';

const battery = MethodChannel('budget/battery');

Future<int?> batteryLevel() async {
  try {
    return await battery.invokeMethod<int>('getBatteryLevel');
  } on PlatformException catch (e) {
    print('Failed: ${e.message}');
    return null;
  }
}
```

Kotlin side, in `android/app/src/main/kotlin/.../MainActivity.kt`:

```kotlin
import android.content.Context
import android.os.BatteryManager
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity : FlutterActivity() {
    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "budget/battery")
            .setMethodCallHandler { call, result ->
                if (call.method == "getBatteryLevel") {
                    val bm = getSystemService(Context.BATTERY_SERVICE) as BatteryManager
                    result.success(bm.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY))
                } else {
                    result.notImplemented()
                }
            }
    }
}
```

Keep your own `package ...` line at the top of the file. The channel name must be exactly the same on both sides, here `budget/battery`. Show the result with a button that calls `batteryLevel()` and prints it. The emulator reports 100 unless you change it in the emulator's Extended controls > Battery.

## Step 5. Stop and run again after Kotlin changes

Hot reload and hot restart only send Dart code. After any change to Kotlin, `AndroidManifest.xml` or a new plugin, stop the app (Shift + F5) and press F5. If you only hot reload, Dart calls the channel and gets `MissingPluginException`, because the Kotlin side was never built.

## Quick check from the video

```dart
A) The channel name is wrong
B) Hot reload only reloads Dart; Kotlin needs a full rebuild
C) Android caches the battery level
```

**Answer:** B) Rebuild for native code

Hot reload swaps Dart code in the VM. Kotlin is compiled into the APK, so stop and run again.
