# performance.timeOrigin

> The high-resolution timestamp that `performance.now()` counts from.

Source: https://skathi.land/web-platform/performance-time-origin/

- Kind: Property (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Performance/timeOrigin

## Examples

### Turn a high-resolution timestamp into a wall-clock time

```ts
export function wallClock(highRes: number): string {
  return new Date(performance.timeOrigin + highRes).toISOString();
}

requestAnimationFrame((t) => console.log("first frame at", wallClock(t)));
```

## Edge cases

- It is a Unix time in milliseconds, fixed when the JS runtime started.

## Related

- [performance.now()](performance-now.md)
- [performance.memory](performance-memory.md)
