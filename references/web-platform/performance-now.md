# performance.now()

> Returns a high-resolution timestamp relative to the time origin.

Source: https://skathi.land/web-platform/performance-now/

- Kind: Method (Language and scheduling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Performance/now

## Syntax

```ts
performance.now(): number
```

## Examples

### Measure how long a sync takes

```ts
export async function timed<T>(label: string, work: () => Promise<T>): Promise<T> {
  const start = performance.now();
  try {
    return await work();
  } finally {
    console.log(label + ": " + (performance.now() - start).toFixed(1) + " ms");
  }
}
```

## Edge cases

- It shares one monotonic clock with `requestAnimationFrame` timestamps and timer deadlines, so a rAF timestamp can be compared with it directly.

## Related

- [performance.timeOrigin](performance-time-origin.md)
- [performance.memory](performance-memory.md)
