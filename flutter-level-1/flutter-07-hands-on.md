# Lesson 7 hands-on: Null safety

Pause the video after each step.

1. Make a nullable note
   - `String? note;   print(note);`
2. See the error, then fix it 3 ways
   - note.length  →  note?.length,  note ?? '',  if (note != null)
3. Try ! on purpose
   - print(note!.length);  run it, read the crash message
4. Find ? in your budget app
   - Ctrl + Shift + F, search for String?  and read each one

## Quick check from the video

```dart
int? count;
print(count ?? 0);

count = 5;
print(count + 1);
```

<details><summary>Answer</summary>

0 / 6

count starts as null, so ?? gives 0. After count = 5, Dart knows it is not null, so count + 1 works: 6.

</details>
