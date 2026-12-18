# Lesson 13 solutions: Row, Column and Container

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Make a Row of three coloured Containers

```dart
      body: Row(
        children: [
          Container(width: 80, height: 80, color: Colors.orange),
          Container(width: 80, height: 80, color: Colors.teal),
          Container(width: 80, height: 80, color: Colors.indigo),
        ],
      ),
```

## Step 2. Try every mainAxisAlignment

Add `mainAxisAlignment:` to the Row and hot reload after each value:

```dart
      body: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [ /* the three boxes */ ],
      ),
```

| Value | What you see |
|---|---|
| start | all three at the left (the default) |
| center | all three in the middle |
| end | all three at the right |
| spaceBetween | first at the left edge, last at the right, the middle one in the centre |
| spaceEvenly | equal gaps everywhere, the edges included |

## Step 3. Change Row to Column

Change `Row(` to `Column(`. The boxes stack from the top, and `mainAxisAlignment` now works top to bottom. `crossAxisAlignment` works across: `CrossAxisAlignment.center` puts them in the middle of the screen's width, `CrossAxisAlignment.end` at the right.

## Step 4. Build the expense tile

```dart
      body: Container(
        margin: const EdgeInsets.all(16),
        padding: const EdgeInsets.all(16),
        decoration: BoxDecoration(
          color: Colors.white,
          borderRadius: BorderRadius.circular(12),
          border: Border.all(color: Colors.black12),
        ),
        child: const Row(
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: [
            Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text('Lunch', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                Text('Food · Today'),
              ],
            ),
            Text('₹ 250', style: TextStyle(fontSize: 18)),
          ],
        ),
      ),
```

## Step 5. Break it on purpose

Set the three boxes in the Row to `width: 200`. On a phone, 600 is wider than the screen, so you see yellow and black stripes at the right edge, and the Debug Console says:

```text
A RenderFlex overflowed by ... pixels on the right.
```

A Row does not wrap or shrink its children. Lesson 14 fixes this with Expanded.

## Quick check from the video

```dart
Row(
  mainAxisAlignment: ???,
  children: [
    Text('Lunch'),
    Text('₹ 250'),
  ],
)
```

**Answer:** MainAxisAlignment.spaceBetween

spaceBetween pushes the first child to the left edge and the last to the right edge. It is a Row, so main = left to right.
