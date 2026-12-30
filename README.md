# Revisions

A small browser game about surviving client feedback.

## What it is

You are a little design file at the bottom of an artboard. Client notes fall from the top like asteroids: "make the logo bigger", "can it pop more?", "try Comic Sans", "my nephew does design". Slide your thumb, or use the arrow keys or A and D, to move out of the way.

Not everything falling is bad. Coffee cups heal you. Good notes ("approved", "love it", "ship it") are worth catching for points, so you are always choosing between dodging and grabbing.

## How you win and lose

- **Win:** survive 60 seconds and the project ships. The win screen says "Shipped."
- **Lose:** every bad note that hits you drains your sanity bar. At zero it is "Back to the drawing board."
- Notes fall faster and more often the longer you last.
- **Score:** seconds survived plus 5 points per good note caught, multiplied by your combo. Each good note caught without taking a hit raises the combo by 1, up to x4. A hit resets it. Your best score is saved on your device.

## The look

An off-white artboard with a faint grid and crop marks, like a file open in a design tool. Tight system sans type, monospace for the HUD numbers, and one strong accent color. Bad notes are yellow sticky notes with real text, good notes are clean white comment cards, coffee is a simple drawn cup. The sanity bar looks like a progress bar in a design tool. Getting hit flashes and shakes the screen a little.

## Tech

- One file, `index.html`. Plain JavaScript, no libraries, drawn on `<canvas>`.
- Plays with touch on a phone and with the keyboard on desktop.
- Every tuning number lives in one `const FEEL = { ... }` block at the top of the file.

## Controls

- Phone: slide your thumb anywhere on the artboard.
- Desktop: Left/Right arrows or A/D. Space or Enter starts and plays again.
