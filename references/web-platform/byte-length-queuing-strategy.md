# ByteLengthQueuingStrategy

> A queuing strategy that counts the bytes of each chunk.

Source: https://skathi.land/web-platform/byte-length-queuing-strategy/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/ByteLengthQueuingStrategy

## Examples

### Upload a file in parts with up to 4 MiB in flight

```ts
const parts = new WritableStream<Uint8Array>(
  { write: (chunk) => uploadPart(chunk) },
  new ByteLengthQueuingStrategy({ highWaterMark: 4 * 1024 * 1024 }),
);
const writer = parts.getWriter();
for await (const chunk of file.stream()) {
  await writer.ready;
  writer.write(chunk);
}
await writer.close();
```

## Edge cases

- `highWaterMark` is required: `new ByteLengthQueuingStrategy({})` throws a `TypeError`.
- A chunk without `byteLength`, such as a string, counts as 1 instead of erroring the stream.
- A chunk handed straight to a waiting reader is not measured: `size` runs only for chunks that are queued.

## Related

- [ReadableStream](readable-stream.md)
- [WritableStream](writable-stream.md)
- [TransformStream](transform-stream.md)
- [CountQueuingStrategy](count-queuing-strategy.md)
