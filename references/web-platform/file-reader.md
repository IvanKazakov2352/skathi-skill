# FileReader

> Reads the contents of a `Blob` or `File` asynchronously.

Source: https://skathi.land/web-platform/file-reader/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/FileReader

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

## Related

- [Blob](blob.md)
- [File](file.md)
