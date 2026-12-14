# navigator.wakeLock

> Keeps the screen from dimming or locking.

Source: https://skathi.land/web-platform/navigator-wake-lock/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/wakeLock

## Behavior

- `screen` wake locks are supported.
- Released when the window is minimized or closed.

## Examples

### Keep the screen on during a presentation

The lock is released while the window is hidden, so it is requested again when the window comes back.

```ts
let lock: WakeLockSentinel | null = null;

async function keepAwake() {
  lock = await navigator.wakeLock.request("screen");
  lock.addEventListener("release", () => (lock = null));
}

document.addEventListener("visibilitychange", () => {
  if (!document.hidden && presenting.value && !lock) keepAwake();
});
```

## Edge cases

- Requesting while the window is hidden rejects with `NotAllowedError`, and so does a refusal from the system.
- Any type but `"screen"` rejects with a `TypeError`.
- All sentinels share one system request, which ends when the last one is released. A second `release()` does nothing.
