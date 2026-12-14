# performance.memory

> Chrome's non-standard figures for the JS heap: used, total and the limit.

Source: https://skathi.land/web-platform/performance-memory/

- Kind: Property (Language and scheduling)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Deprecated on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Performance/memory

## Syntax

```ts
readonly performance.memory: MemoryInfo
```

## Behavior

- `usedJSHeapSize` is the bytes of the objects the last collection found alive, and `totalJSHeapSize` the bytes the heap has reserved, read from JavaScriptCore when the property is read. As in Chrome, they leave out the bytes of ArrayBuffers and other memory JS objects hold outside the heap.
- `jsHeapSizeLimit` is the memory JavaScriptCore sizes its heap against: the machine's RAM, or less where the OS caps the process. JavaScriptCore has no fixed heap limit as V8 has.
- Each read gives a new object. The figures are not rounded or delayed as Chrome's are.

## Related

- [performance.now()](performance-now.md)
- [performance.timeOrigin](performance-time-origin.md)
