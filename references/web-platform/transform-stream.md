# TransformStream

> A pair of streams that transforms the chunks written to it.

Source: https://skathi.land/web-platform/transform-stream/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/TransformStream

## Examples

### Read a picked file line by line

It splits on the newline byte before decoding, so a character cut between two chunks is never decoded in halves.

```ts
function lines(): TransformStream<Uint8Array, string> {
  const decoder = new TextDecoder();
  let rest = new Uint8Array(0);
  return new TransformStream({
    transform(chunk, controller) {
      const bytes = new Uint8Array(rest.length + chunk.length);
      bytes.set(rest);
      bytes.set(chunk, rest.length);
      let start = 0;
      for (let i = bytes.indexOf(10); i !== -1; i = bytes.indexOf(10, start)) {
        controller.enqueue(decoder.decode(bytes.subarray(start, i)));
        start = i + 1;
      }
      rest = bytes.slice(start);
    },
    flush(controller) {
      if (rest.length) controller.enqueue(decoder.decode(rest));
    },
  });
}

for await (const line of file.stream().pipeThrough(lines())) importRow(line);
```

### Turn records into NDJSON

```ts
const toNdjson = new TransformStream<object, string>({
  transform(record, controller) {
    controller.enqueue(JSON.stringify(record) + "\n");
  },
});

const ndjson = ReadableStream.from(records).pipeThrough(toNdjson);
```

## Edge cases

- Without a `transform` function, chunks pass through unchanged.
- An exception in `transform` errors both sides: the pending `write()` rejects, and the readable side errors with the same value.
- If `flush` throws, the readable side errors first, then the writer's `close()` rejects.
- `controller.terminate()` closes the readable side and errors the writable side with a `TypeError`.

## Related

- [ReadableStream](readable-stream.md)
- [WritableStream](writable-stream.md)
- [ByteLengthQueuingStrategy](byte-length-queuing-strategy.md)
- [CountQueuingStrategy](count-queuing-strategy.md)
