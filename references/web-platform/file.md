# File

> A `Blob` with a file name and a modification time.

Source: https://skathi.land/web-platform/file/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/File
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/file.rs)

## Syntax

```ts
interface File extends Blob {
    readonly name: string;
    readonly lastModified: number;
    readonly lastModifiedDate: Date;
    readonly webkitRelativePath: string;
}
new File(fileBits: Iterable<BlobPart>, fileName: string, options?: FilePropertyBag): File
```

## Examples

### Name a generated report before sharing it

```ts
shareButton.addEventListener("click", async () => {
  const report = new File([csv], "report-2026-11.csv", { type: "text/csv" });
  if (navigator.canShare({ files: [report] })) {
    await navigator.share({ files: [report], title: "Monthly report" });
  }
});
```

## Edge cases

- `new File(bits)` without a name throws a `TypeError`.
- `lastModified` is floored to whole milliseconds, `NaN` becomes 0, and the default is the time of construction.
- `new File([picked], "renamed.txt")` stays backed by the file on disk and is read only when needed.

## Types

### BlobPart

```ts
type BlobPart = Blob | ArrayBuffer | ArrayBufferView | string;
```

### FilePropertyBag

```ts
interface FilePropertyBag extends BlobPropertyBag {
    lastModified?: number;
}
```

## Related

- [Blob](blob.md)
- [FileList](file-list.md)
- [FileReader](file-reader.md)
