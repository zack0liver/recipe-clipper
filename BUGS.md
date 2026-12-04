# NomBook — Bugs

Only things that are **broken or not working as intended**. Ideas, new features, polish and design changes go in `ENHANCEMENTS.md`.

**OS matters for NomBook.** It must work on an iPad 2 (iOS 9.3.5 / Safari 9), so always note the device and iOS version. Anything that breaks on that iPad is a bug, even if it works in modern browsers.

## How to log a bug

Add it under **Open** with the next number:

```
### BUG-00N: Short description
- **Found:** YYYY-MM-DD
- **What happens:** what goes wrong
- **Expected:** what should happen instead
- **Steps:** how to make it happen (skip if obvious)
- **Where:** device and iOS / Safari version — required here (e.g. iPad 2, iOS 9.3.5)
- **Notes:** suspected cause, what's been tried (optional)
```

When it's fixed, move it to **Fixed** and add a `**Fixed:**` line with the date and what changed.

## Open

_None._

## Fixed

### BUG-001: Text size button too close to Back button
- **What happens:** On the detail view, A+/A- floats right but overlaps or sits too close to the Back button on narrow screens.
- **Fixed:** Session 2.

### BUG-002: Large text size too big
- **What happens:** Doubling base font sizes (32px body text, 48px title) is excessive — hard to read in context.
- **Fixed:** Session 2.
