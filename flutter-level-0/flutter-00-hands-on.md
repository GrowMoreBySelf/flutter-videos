# Lesson 0 hands-on: look around your project

Keep VS Code open. Do not change anything yet.

1. Check your tools
   - In VS Code, open the terminal with Ctrl + ` (back tick).
   - Type `flutter doctor` and press Enter.
   - You should see: green ticks for Flutter, Android toolchain, Android Studio, VS Code and Connected device.
   - A red cross comes with a hint that says how to fix it. flutter doctor only checks; it changes nothing.

2. Find your code
   - Open your budget app folder (File > Open Folder).
   - In the Explorer on the left, open the `lib` folder, then `main.dart`.
   - You should see: the `void main()` line. This is where your app starts.

3. Read the settings file
   - Open `pubspec.yaml`.
   - Find `name:`. That is your app's name.
   - Find `dependencies:`. Those are the packages your app uses.
