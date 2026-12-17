# Lesson 18 hands-on: Lists with ListView.builder

Pause the video after each step.

1. Make a list of 1000 strings
   - `final rows = List.generate(1000, (i) => 'Expense $i');`
2. Show them with ListView.builder
   - `itemCount: rows.length,  itemBuilder: (c, i) => ListTile(title: Text(rows[i]))`
3. Print inside itemBuilder and scroll
   - watch the debug console: rows are built as they appear
4. Add with a FAB
   - `setState(() => rows.add('New one'));`
5. Put it under a title in a Column
   - see the unbounded height error, then fix with Expanded

## Quick check from the video

```dart
ListView.builder(
  itemCount: 1000,
  itemBuilder: (context, i) {
    print('building $i');
    return ListTile(title: Text('Row $i'));
  },
)
```

<details><summary>Answer</summary>

About 10, not 1000

Only the rows on screen, plus a small cache, are built. Scroll, and the console prints more.

</details>
