# FileReader

> Reads the contents of a `Blob` or `File` asynchronously.

Source: https://skathi.land/web-platform/file-reader/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/FileReader
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/file_reader.rs)

## Syntax

```ts
interface FileReader extends EventTarget {
    readonly readyState: 0 | 1 | 2;
    readonly result: string | ArrayBuffer | null;
    readonly error: DOMException | null;
    readonly EMPTY: 0;
    readonly LOADING: 1;
    readonly DONE: 2;
    readAsArrayBuffer(blob: Blob): void;
    readAsBinaryString(blob: Blob): void;
    readAsText(blob: Blob, encoding?: string): void;
    readAsDataURL(blob: Blob): void;
    abort(): void;
    onloadstart: ((ev: ProgressEvent) => unknown) | null;
    onprogress: ((ev: ProgressEvent) => unknown) | null;
    onload: ((ev: ProgressEvent) => unknown) | null;
    onerror: ((ev: ProgressEvent) => unknown) | null;
    onabort: ((ev: ProgressEvent) => unknown) | null;
    onloadend: ((ev: ProgressEvent) => unknown) | null;
}
new FileReader(): FileReader
readonly FileReader.EMPTY: 0
readonly FileReader.LOADING: 1
readonly FileReader.DONE: 2
```

## Examples

### Preview a picked image

```ts
function preview(file: File) {
  const reader = new FileReader();
  reader.onload = () => (thumbnail.value = reader.result as string);
  reader.onerror = () => console.error("Could not read " + file.name, reader.error);
  reader.readAsDataURL(file);
}
```

### Read text in a legacy encoding

```ts
const reader = new FileReader();
reader.onload = () => importSubtitles(reader.result as string);
reader.readAsText(file, "shift_jis");
```

## Edge cases

- Starting a read while one is running throws `InvalidStateError`.
- Events fire as `loadstart`, `progress`, then `load` or `error`, then `loadend`. A new read started in `onload` suppresses the first read's `loadend`.
- `readAsDataURL` of a Blob with no type produces `data:application/octet-stream;base64,...`.

## Types

### DOMException

```ts
interface DOMException {
    readonly name: string;
    readonly message: string;
    readonly code: number;
}
new DOMException(message?: string, name?: string): DOMException
```

### ProgressEvent

```ts
interface ProgressEvent extends Event {
    readonly lengthComputable: boolean;
    readonly loaded: number;
    readonly total: number;
}
new ProgressEvent(type: string, eventInitDict?: ProgressEventInit): ProgressEvent
```

## Related

- [Blob](blob.md)
- [File](file.md)
