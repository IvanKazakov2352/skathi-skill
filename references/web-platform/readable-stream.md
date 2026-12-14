# ReadableStream

> A source of data that can be read in chunks.

Source: https://skathi.land/web-platform/readable-stream/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/ReadableStream
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/streams/readable.rs)

## Syntax

```ts
interface ReadableStream<R = unknown> extends AsyncIterable<R> {
    getReader(): ReadableStreamDefaultReader<R>;
    cancel(reason?: unknown): Promise<void>;
    pipeTo(destination: WritableStream<R>, options?: {
        preventClose?: boolean;
        preventAbort?: boolean;
        preventCancel?: boolean;
        signal?: AbortSignal;
    }): Promise<void>;
    readonly locked: boolean;
}
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Methods | `tee`, `pipeThrough` |

## Behavior

- `ReadableStream.from` is supported.

## Examples

### Stream search results page by page

```ts
async function* pages(query: string) {
  for (let page = 1; ; page++) {
    const res = await fetch("https://api.example.com/v1/search?q=" + encodeURIComponent(query) + "&page=" + page);
    const batch: unknown[] = await res.json();
    if (batch.length === 0) return;
    yield* batch;
  }
}

for await (const item of ReadableStream.from(pages("invoices"))) {
  addRow(item);
}
```

### Wrap a timer as a stream you can cancel

```ts
function ticks(intervalMs: number): ReadableStream<number> {
  let timer = 0;
  return new ReadableStream({
    start(controller) {
      timer = setInterval(() => controller.enqueue(Date.now()), intervalMs);
    },
    cancel() {
      clearInterval(timer);
    },
  });
}

const reader = ticks(1000).getReader();
const { value } = await reader.read();
await reader.cancel();
```

## Edge cases

- A negative or `NaN` `highWaterMark` throws a `RangeError`. The default is 1.
- `enqueue` after `close()` throws a `TypeError`, and so does a second `getReader()` while the first reader holds the lock.
- Leaving a `for await` loop early cancels the stream. Iterate `stream.values({ preventCancel: true })` to keep it open.
- `blob.stream()` and `file.stream()` deliver 64 KiB chunks.

## Limitations

- Byte streams are not supported: `type: "bytes"` and `getReader({ mode: "byob" })` throw a `TypeError`. Enqueue `Uint8Array` chunks on a default stream instead.

## Types

### ReadableStreamDefaultReader

```ts
interface ReadableStreamDefaultReader<R = unknown> {
    read(): Promise<ReadableStreamReadResult<R>>;
    cancel(reason?: unknown): Promise<void>;
    releaseLock(): void;
}
```

## Related

- [WritableStream](writable-stream.md)
- [TransformStream](transform-stream.md)
- [ByteLengthQueuingStrategy](byte-length-queuing-strategy.md)
- [CountQueuingStrategy](count-queuing-strategy.md)
