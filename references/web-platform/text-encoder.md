# TextEncoder

> Encodes a string into UTF-8 bytes.

Source: https://skathi.land/web-platform/text-encoder/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/TextEncoder
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/textcodec.rs)

## Syntax

```ts
interface TextEncoder {
    readonly encoding: "utf-8";
    encode(input?: string): Uint8Array<ArrayBuffer>;
    encodeInto(source: string, destination: Uint8Array): TextEncoderEncodeIntoResult;
}
new TextEncoder(): TextEncoder
```

## Examples

### Check a message's size in bytes before sending it

```ts
const encoder = new TextEncoder();

function fitsInFrame(text: string): boolean {
  return encoder.encode(text).byteLength <= 4096;
}
```

### Write a length-prefixed string into a fixed buffer

```ts
const frame = new Uint8Array(256);
const { read, written } = new TextEncoder().encodeInto(title, frame.subarray(4));
new DataView(frame.buffer).setUint32(0, written);
if (read < title.length) console.warn("Title cut to fit the frame");
```

## Edge cases

- `encodeInto` writes whole characters only: a character that does not fit is left out, and `read` counts UTF-16 code units.
- `encodeInto` throws a `TypeError` unless the destination is a `Uint8Array`.
- `encode()` with no argument returns an empty `Uint8Array`.

## Types

### TextEncoderEncodeIntoResult

```ts
interface TextEncoderEncodeIntoResult {
    read: number;
    written: number;
}
```

## Related

- [TextDecoder](text-decoder.md)
