# Lesson 7 solutions: Null safety

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make a nullable note

```dart
  String? note;
  print(note); // null
```

The `?` after `String` means "a String, or null". With no value given, it starts as `null`.

## Step 2. See the error, then fix it 3 ways

Write `print(note.length);` and VS Code shows:

```text
The property 'length' can't be unconditionally accessed because the receiver can be 'null'.
```

Three fixes:

```dart
  print(note?.length);       // null: ?. stops if note is null
  print(note ?? '');         // prints an empty line: ?? gives a fallback
  if (note != null) {
    print(note.length);      // safe: Dart knows note is not null here
  }
```

Set `note = 'Paid in cash';` and run again. Now the three lines print `12`, `Paid in cash` and `12`.

## Step 3. Try ! on purpose

With `note` still `null`:

```dart
  print(note!.length);
```

It compiles, but `dart run` crashes with:

```text
Unhandled exception:
Null check operator used on a null value
```

`!` tells Dart "trust me, this is not null". When that is wrong, the app crashes. Use `?.`, `??` or an `if` check instead, and keep `!` for values you are sure about.

## Step 4. Find ? in your budget app

Open your budget app, press Ctrl + Shift + F and search for `String?`. Each result is a value that is allowed to be empty, for example an optional note on an expense. Look at how each one is read: you should find `?.`, `??` or an `if (x != null)` check near it.

## Everything together

```dart
// bin/dart_practice.dart
void main() {
  String? note;
  print(note);

  print(note?.length);
  print(note ?? '');
  if (note != null) {
    print(note.length);
  }

  note = 'Paid in cash';
  print(note.length);
}
```

## Quick check from the video

```dart
int? count;
print(count ?? 0);

count = 5;
print(count + 1);
```

**Answer:** 0 / 6

count starts as null, so ?? gives 0. After count = 5, Dart knows it is not null, so count + 1 works: 6.
