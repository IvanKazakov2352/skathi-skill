# queueMicrotask

> Queues a function to run as a microtask, before control returns to the event loop.

Source: https://skathi.land/web-platform/queue-microtask/

- Kind: Function (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/queueMicrotask

## Syntax

```ts
queueMicrotask(cb: () => void): void
```

## Examples

### Batch several state changes into one save

Every `markDirty` call in the same task ends up in one `save` call.

```ts
const dirty = new Set<string>();
let scheduled = false;

export function markDirty(noteId: string, save: (ids: string[]) => void) {
  dirty.add(noteId);
  if (scheduled) return;
  scheduled = true;
  queueMicrotask(() => {
    scheduled = false;
    save([...dirty]);
    dirty.clear();
  });
}
```

## Edge cases

- A value that is not callable throws a `TypeError` (`queueMicrotask: argument must be callable`).
- Timers and `requestAnimationFrame` callbacks that run in the same pump share one microtask checkpoint at the end of the pump: two timers due together both run before a microtask the first one queued. A browser runs that microtask between them.
- Each input event the host dispatches gets its own checkpoint, so microtasks queued by a `keydown` listener run before the `keyup` listeners.

## Related

- [setTimeout](set-timeout.md)
- [setInterval](set-interval.md)
