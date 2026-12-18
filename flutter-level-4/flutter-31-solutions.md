# Lesson 31 solutions: Firebase

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Create a Firebase project

1. Go to console.firebase.google.com and sign in with your Google account.
2. Click **Create a project**, name it, for example `budget-app`, and click through. Google Analytics is optional.
3. In the left menu, Build > **Firestore Database** > Create database. Pick a location near you (for India, asia-south1). For learning, start in **test mode**. Test mode lets anyone read and write for 30 days, so never keep real data in it.

The free Spark plan is enough for this course.

## Step 2. Install the tools and configure

You need Node.js for the Firebase CLI. Then, in the terminal:

```bash
npm install -g firebase-tools
firebase login
dart pub global activate flutterfire_cli
```

In your app's folder:

```bash
flutterfire configure
```

Pick your project and tick **android**. It creates `lib/firebase_options.dart` and registers the Android app for you. If `flutterfire` is not found, add the folder that `dart pub global activate` printed to your PATH and open a new terminal.

Add the packages:

```bash
flutter pub add firebase_core cloud_firestore
```

## Step 3. Initialise Firebase in main()

```dart
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  runApp(const MyApp());
}
```

`ensureInitialized()` must come first, because `initializeApp` talks to Android before `runApp`.

## Step 4. Write FirestoreExpenseRepository

```dart
// lib/data/firestore_expense_repository.dart
import 'package:cloud_firestore/cloud_firestore.dart';

import 'expense.dart';
import 'expense_repository.dart';

class FirestoreExpenseRepository implements ExpenseRepository {
  final _col = FirebaseFirestore.instance.collection('expenses');

  @override
  Future<List<Expense>> all() async {
    final snap = await _col.get();
    return snap.docs.map((d) => Expense.fromJson(d.data())).toList();
  }

  @override
  Future<void> add(Expense e) => _col.add(e.toJson());
}
```

In `main.dart`, swap one line:

```dart
      create: (_) => ExpenseViewModel(FirestoreExpenseRepository())..load(),
```

Stop the app and press F5. Your screens stay exactly the same, because they only know the `ExpenseRepository` interface from lesson 28.

## Step 5. Add an expense, then watch it in the console

Add an expense in the app. In the Firebase console, open Firestore Database > **Data**. An `expenses` collection appears with a document holding your `title` and `amount`. Add another one in the app and it shows in the console within a second or two.

## Quick check from the video

```dart
A) An exception; nothing saved
B) Saved locally, UI updates, synced when online
C) The app waits until online
```

**Answer:** B) Offline first

Firestore caches writes on the phone and syncs them when the connection returns.
