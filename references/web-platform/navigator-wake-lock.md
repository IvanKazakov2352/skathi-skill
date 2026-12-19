# navigator.wakeLock

> Keeps the screen from dimming or locking.

Source: https://skathi.land/web-platform/navigator-wake-lock/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/wakeLock

## Behavior

- A `screen` request resolves once the system accepts it. On Linux it uses the desktop portal or, when Inhibit is unavailable or returns a nonzero response, Wayland idle inhibition on the app’s windows.
- The lock ends when the window is minimized or closed. For work that continues in the background, use [`power.keepAwake()`](../std/power.md).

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
