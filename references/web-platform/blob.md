# Blob

> Immutable raw data with a MIME type.

Source: https://skathi.land/web-platform/blob/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Blob
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/blob.rs)

## Syntax

```ts
interface Blob {
    readonly size: number;
    readonly type: string;
    arrayBuffer(): Promise<ArrayBuffer>;
    bytes(): Promise<Uint8Array>;
    text(): Promise<string>;
    slice(start?: number, end?: number, contentType?: string): Blob;
    stream(): ReadableStream<Uint8Array>;
}
new Blob(blobParts?: Iterable<BlobPart>, options?: BlobPropertyBag): Blob
```

## Examples

### Check a file's type from its first bytes

Only the sliced bytes are read from disk.

```ts
async function isPng(file: File): Promise<boolean> {
  const head = await file.slice(0, 8).bytes();
  return head[0] === 0x89 && head[1] === 0x50 && head[2] === 0x4e && head[3] === 0x47;
}
```

### Offer generated CSV as a download

```vue
<script setup lang="ts">
import { computed, onUnmounted, watch } from "vue";

const props = defineProps<{ rows: string[][] }>();
const href = computed(() => {
  const csv = props.rows.map((row) => row.join(",")).join("\r\n");
  return URL.createObjectURL(new Blob([csv], { type: "text/csv" }));
});
watch(href, (_, old) => URL.revokeObjectURL(old));
onUnmounted(() => URL.revokeObjectURL(href.value));
</script>

<template>
  <a :href="href" download="report.csv">Export CSV</a>
</template>
```

## Edge cases

- `type` is lowercased, and a type with a character outside U+0020–U+007E becomes `""`.
- `slice()` never copies, and a slice of a picked file reads nothing until you call `text()`, `arrayBuffer()`, `bytes()` or `stream()`.
- Reading a picked file that changed on disk after it was picked rejects with `NotReadableError`.
- `endings: "native"` turns every CR, LF and CRLF in string parts into the platform's line break. Any value but `"native"` or `"transparent"` throws a `TypeError`.
- A file-backed Blob used as a `fetch` body, in `FormData` or in `WebSocket.send` is read on the UI thread; past 16 MiB an advisory names `stream()`.

## Types

### BlobPart

```ts
type BlobPart = Blob | ArrayBuffer | ArrayBufferView | string;
```

### BlobPropertyBag

```ts
interface BlobPropertyBag {
    type?: string;
    endings?: "transparent" | "native";
}
```

## Related

- [File](file.md)
- [FileReader](file-reader.md)
