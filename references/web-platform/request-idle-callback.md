# requestIdleCallback

> Calls a function when the event loop is idle.

Source: https://skathi.land/web-platform/request-idle-callback/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/requestIdleCallback

## Behavior

- Driven by the window's frame loop.

## Examples

### Build a search index without blocking typing

```ts
export function indexInBackground(docs: { id: string; text: string }[], index: Map<string, string[]>) {
  let next = 0;
  const work = (deadline: IdleDeadline) => {
    while (next < docs.length && deadline.timeRemaining() > 0) {
      const doc = docs[next++]!;
      for (const word of doc.text.toLowerCase().split(/\W+/)) {
        if (word) index.set(word, [...(index.get(word) ?? []), doc.id]);
      }
    }
    if (next < docs.length) requestIdleCallback(work);
  };
  requestIdleCallback(work);
}
```

## Edge cases

- The callbacks run after each frame's `requestAnimationFrame` callbacks, every drawn frame.
- The budget is about 4 ms, shared by every idle callback of that frame; `timeRemaining()` counts down from it and stops at `0`.
- The `timeout` option is ignored and `didTimeout` is always `false`.
- While the window draws no frames (minimized or hidden), idle callbacks wait for the next drawn frame; a browser still runs them, late.

## Related

- [requestAnimationFrame](request-animation-frame.md)
