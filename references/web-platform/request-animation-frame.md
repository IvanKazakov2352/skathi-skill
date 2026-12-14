# requestAnimationFrame

> Calls a function before the next repaint.

Source: https://skathi.land/web-platform/request-animation-frame/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/requestAnimationFrame

## Syntax

```ts
requestAnimationFrame(callback: FrameRequestCallback): number
```

## Behavior

- Driven by the window's frame loop.

## Examples

### Animate a progress ring from script

```ts
export function animateRing(ring: HTMLElement, to: number, duration = 400) {
  const from = Number(ring.dataset.value ?? 0);
  let start = 0;
  const step = (now: number) => {
    start ||= now;
    const t = Math.min((now - start) / duration, 1);
    const value = from + (to - from) * (1 - (1 - t) ** 3);
    ring.style.setProperty("--progress", String(value));
    if (t < 1) requestAnimationFrame(step);
    else ring.dataset.value = String(to);
  };
  requestAnimationFrame(step);
}
```

### Coalesce pointer moves into one update per frame

```ts
let frame = 0;
let lastX = 0;

export function onSplitterMove(e: PointerEvent, apply: (x: number) => void) {
  lastX = e.clientX;
  if (frame) return;
  frame = requestAnimationFrame(() => {
    frame = 0;
    apply(lastX);
  });
}
```

## Edge cases

- Every callback in a frame gets the same timestamp, the `performance.now()` value at the start of that frame's pump.
- A callback registered from inside a callback runs in the next frame.
- `cancelAnimationFrame` called from a callback does not stop another callback of the same frame; that one still runs. It does stop callbacks registered for the next frame.
- While the window is minimized, hidden or fully covered, no callbacks run; they wait for the next drawn frame. Timers keep running.

## Types

### FrameRequestCallback

```ts
type FrameRequestCallback = (time: number) => void;
```

## Related

- [requestIdleCallback](request-idle-callback.md)
