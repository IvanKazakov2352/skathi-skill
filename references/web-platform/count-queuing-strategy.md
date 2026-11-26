# CountQueuingStrategy

> A queuing strategy that counts chunks.

Source: https://skathi.land/web-platform/count-queuing-strategy/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/CountQueuingStrategy

## Examples

### Warn when a slow consumer lets messages pile up

```ts
const inbox = new ReadableStream(
  {
    start(controller) {
      socket.onmessage = (e) => {
        controller.enqueue(JSON.parse(e.data));
        if (controller.desiredSize! <= 0) console.warn("Inbox is backing up");
      };
    },
  },
  new CountQueuingStrategy({ highWaterMark: 10 }),
);
```

## Edge cases

- `highWaterMark` is required: `new CountQueuingStrategy({})` throws a `TypeError`.
- A chunk handed straight to a waiting reader is not counted.

## Related

- [ReadableStream](readable-stream.md)
- [WritableStream](writable-stream.md)
- [TransformStream](transform-stream.md)
- [ByteLengthQueuingStrategy](byte-length-queuing-strategy.md)
