# TouchEvent

> An event from a touch surface, with its list of touch points.

Source: https://skathi.land/web-platform/touch-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/TouchEvent

## Behavior

- Constructible.

## Examples

### Test a swipe handler with synthesized touches

Handle real input with pointer events, which the host does deliver.

```ts
export function simulateSwipe(card: HTMLElement, fromX: number, toX: number) {
  const touch = (x: number) => new Touch({ identifier: 1, target: card, clientX: x, clientY: 100 });
  card.dispatchEvent(new TouchEvent("touchstart", { touches: [touch(fromX)], bubbles: true }));
  card.dispatchEvent(new TouchEvent("touchmove", { touches: [touch(toX)], bubbles: true }));
  card.dispatchEvent(new TouchEvent("touchend", { changedTouches: [touch(toX)], bubbles: true }));
}
```

## Edge cases

- `new Touch()` without a `target` throws a `TypeError`.
- A `touches` entry that is not a `Touch` throws a `TypeError` from the `TouchEvent` constructor.

## Limitations

- The host does not deliver touch input yet.

## Related

- [PointerEvent](pointer-event.md)
