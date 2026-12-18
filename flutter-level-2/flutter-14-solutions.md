# Lesson 14 solutions: Expanded, Stack and spacing

Try each step from the hands-on sheet yourself first, then compare. This is one way to do it, and yours can be different and still right.

## Step 1. Fix last lesson's overflow

Wrap each box in `Expanded` and drop the width:

```dart
      body: Row(
        children: [
          Expanded(child: Container(height: 80, color: Colors.orange)),
          Expanded(child: Container(height: 80, color: Colors.teal)),
          Expanded(child: Container(height: 80, color: Colors.indigo)),
        ],
      ),
```

The stripes are gone. The three boxes share the width equally.

## Step 2. Give one box flex: 2

```dart
          Expanded(flex: 2, child: Container(height: 80, color: Colors.orange)),
```

The flex values are now 2 + 1 + 1 = 4, so the orange box takes 2/4, which is half the width.

## Step 3. Make an expense row with Spacer

```dart
      body: const Padding(
        padding: EdgeInsets.all(16),
        child: Row(
          children: [
            Text('Lunch'),
            SizedBox(width: 12),
            Text('Food'),
            Spacer(),
            Text('₹ 250'),
          ],
        ),
      ),
```

`SizedBox` gives a fixed 12-pixel gap. `Spacer` takes all the space left, which pushes the amount to the right edge.

## Step 4. Category chips with Wrap

```dart
      body: const Padding(
        padding: EdgeInsets.all(16),
        child: Wrap(
          spacing: 8,
          runSpacing: 8,
          children: [
            Chip(label: Text('Food')),
            Chip(label: Text('Rent')),
            Chip(label: Text('Travel')),
            Chip(label: Text('Bills')),
            Chip(label: Text('Shopping')),
            Chip(label: Text('Health')),
            Chip(label: Text('Fun')),
            Chip(label: Text('Gifts')),
          ],
        ),
      ),
```

The chips move to a new line when there is no room. Rotate the emulator: more chips fit on each line, and there is still no overflow.

## Step 5. A card with a badge

```dart
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Stack(
          children: [
            Container(
              height: 120,
              decoration: BoxDecoration(
                color: Colors.indigo.shade50,
                borderRadius: BorderRadius.circular(12),
              ),
              alignment: Alignment.center,
              child: const Text('Food budget: ₹ 6,000', style: TextStyle(fontSize: 18)),
            ),
            Positioned(
              top: 8,
              right: 8,
              child: Container(
                padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 2),
                decoration: BoxDecoration(
                  color: Colors.red,
                  borderRadius: BorderRadius.circular(10),
                ),
                child: const Text('80%', style: TextStyle(color: Colors.white)),
              ),
            ),
          ],
        ),
      ),
```

A Stack draws its children on top of each other. `Positioned` places the badge 8 pixels from the card's top right corner.

## Quick check from the video

```dart
Row(children: [
  SizedBox(width: 60),
  Expanded(flex: 1, child: a),
  Expanded(flex: 2, child: b),
])
```

**Answer:** a = 80,  b = 160

300 − 60 = 240 left. Total flex is 3, so one share is 80. a gets 1 share, b gets 2.
