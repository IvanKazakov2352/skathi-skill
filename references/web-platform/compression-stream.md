# CompressionStream

> Compresses a stream of data with gzip or deflate.

Source: https://skathi.land/web-platform/compression-stream/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/CompressionStream

## Examples

### Gzip a backup before you save it

Collect the chunks yourself: `new Response(stream)` does not accept a stream here.

```ts
async function gzip(data: Blob): Promise<Blob> {
  const chunks: Uint8Array[] = [];
  for await (const chunk of data.stream().pipeThrough(new CompressionStream("gzip"))) {
    chunks.push(chunk);
  }
  return new Blob(chunks, { type: "application/gzip" });
}

const backup = await gzip(new Blob([JSON.stringify(database)]));
```

## Edge cases

- The formats are `"gzip"`, `"deflate"` and `"deflate-raw"`, matched case-sensitively: `"GZIP"` or `"br"` throws a `TypeError`.
- Chunks must be an `ArrayBuffer` or a typed array. A string chunk errors the stream with a `TypeError`; encode it with `TextEncoder` first.
- Small writes often produce no output until the writable side closes, and empty chunks are never enqueued.

## Related

- [DecompressionStream](decompression-stream.md)
- [TransformStream](transform-stream.md)
