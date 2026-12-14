# TextDecoder

> Decodes bytes in a text encoding into a string.

Source: https://skathi.land/web-platform/text-decoder/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/TextDecoder
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/textcodec.rs)

## Syntax

```ts
interface TextDecoder {
    readonly encoding: string;
    readonly fatal: boolean;
    readonly ignoreBOM: boolean;
    decode(input?: BufferSource, options?: TextDecodeOptions): string;
}
new TextDecoder(label?: string, options?: TextDecoderOptions): TextDecoder
```

## Examples

### Import a legacy Windows-1251 export

```ts
async function readLegacyCsv(file: File): Promise<string[][]> {
  const text = new TextDecoder("windows-1251").decode(await file.arrayBuffer());
  return text.split(/\r?\n/).map((line) => line.split(";"));
}
```

### Reject a file that is not valid UTF-8

```ts
const strict = new TextDecoder("utf-8", { fatal: true });
try {
  notes.value = strict.decode(await file.arrayBuffer());
} catch {
  showError(file.name + " is not a UTF-8 text file");
}
```

## Edge cases

- An unknown label throws a `RangeError`. `encoding` reports the canonical name, such as `"windows-1251"` for `"cp1251"`.
- A leading BOM of the decoder's own encoding is removed unless `ignoreBOM` is `true`. A BOM never switches the encoding.
- With `fatal: true`, invalid input throws a `TypeError`.
- With `{ stream: true }` a character cut between two chunks is held until the next call, in every encoding. A call without it, or `decode()` with no input, flushes: a dangling partial character becomes U+FFFD, or a `TypeError` with `fatal`.

## Types

### BufferSource

```ts
type BufferSource = ArrayBufferView | ArrayBuffer;
```

### TextDecodeOptions

```ts
interface TextDecodeOptions {
    /** More input follows: a character split at the end is held for the next call, which a call without it flushes. */
    stream?: boolean;
}
```

### TextDecoderOptions

```ts
interface TextDecoderOptions {
    fatal?: boolean;
    ignoreBOM?: boolean;
}
```

## Related

- [TextEncoder](text-encoder.md)
