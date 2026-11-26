# DecompressionStream

> Decompresses a stream of gzip or deflate data.

Source: https://skathi.land/web-platform/decompression-stream/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/DecompressionStream

## Examples

### Open a gzipped JSON file the user picked

```ts
async function readGzipJson(file: File) {
  const chunks: Uint8Array[] = [];
  for await (const chunk of file.stream().pipeThrough(new DecompressionStream("gzip"))) {
    chunks.push(chunk);
  }
  return JSON.parse(await new Blob(chunks).text());
}
```

## Edge cases

- Truncated input errors the stream with a `TypeError` when the writable side closes. It never yields a short result.
- A gzip stream whose checksum or length does not match, or whose header is not gzip, errors the stream with a `TypeError`.

## Related

- [CompressionStream](compression-stream.md)
- [TransformStream](transform-stream.md)
