# Lesson 31 hands-on: Firebase

Pause the video after each step.

1. Create a Firebase project
   - console.firebase.google.com (free Spark plan)
2. Install the tools and configure
   - `firebase login  then  flutterfire configure`
3. Initialise Firebase in main()
   - `await Firebase.initializeApp(...)`
4. Write FirestoreExpenseRepository
   - swap it in main.dart; screens stay the same
5. Add an expense, then watch it in the console
   - Firestore Database > Data

## Quick check from the video

```dart
A) An exception; nothing saved
B) Saved locally, UI updates, synced when online
C) The app waits until online
```

<details><summary>Answer</summary>

B) Offline first

Firestore caches writes on the phone and syncs them when the connection returns.

</details>
