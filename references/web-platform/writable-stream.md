# WritableStream

> A destination that data can be written to in chunks.

Source: https://skathi.land/web-platform/writable-stream/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WritableStream
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/streams/writable.rs)

## Syntax

```ts
interface WritableStream<W = unknown> {
    getWriter(): WritableStreamDefaultWriter<W>;
    close(): Promise<void>;
    abort(reason?: unknown): Promise<void>;
    readonly locked: boolean;
}
```

## Examples

### Save a compressed export to a file the user picks

The file's writable is a `WritableStream`, so a pipe can end in it; `pipeTo` closes it, which saves the file.

```ts
exportButton.addEventListener("click", async () => {
  const handle = await showSaveFilePicker({ suggestedName: "session.log.gz" });
  const file = await handle.createWritable();
  await sessionLog.stream().pipeThrough(new CompressionStream("gzip")).pipeTo(file);
});
```

### Send telemetry through a sink with a bounded queue

```ts
const telemetry = new WritableStream<string>(
  {
    async write(line) {
      await fetch("https://telemetry.example.com/ingest", { method: "POST", body: line });
    },
  },
  new CountQueuingStrategy({ highWaterMark: 8 }),
);
const writer = telemetry.getWriter();

async function track(event: string) {
  await writer.ready;
  writer.write(JSON.stringify({ event, at: Date.now() }));
}
```

## Edge cases

- `write()` after `close()` rejects with a `TypeError`. So do `write()`, `close()` and `abort()` on a writer after `releaseLock()`.
- `abort()` and `close()` on a locked stream reject with a `TypeError`: call them on the writer.
- A `size()` that returns a negative, `NaN` or infinite number errors the stream with a `RangeError`.

## Types

### WritableStreamDefaultWriter

```ts
interface WritableStreamDefaultWriter<W = unknown> {
    write(chunk: W): Promise<void>;
    close(): Promise<void>;
    abort(reason?: unknown): Promise<void>;
    releaseLock(): void;
    readonly ready: Promise<void>;
    readonly closed: Promise<void>;
    readonly desiredSize: number | null;
}
```

## Related

- [ReadableStream](readable-stream.md)
- [TransformStream](transform-stream.md)
- [ByteLengthQueuingStrategy](byte-length-queuing-strategy.md)
- [CountQueuingStrategy](count-queuing-strategy.md)
