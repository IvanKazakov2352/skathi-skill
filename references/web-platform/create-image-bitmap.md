# createImageBitmap

> Decodes an image source into an `ImageBitmap`.

Source: https://skathi.land/web-platform/create-image-bitmap/

- Kind: Function (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/createImageBitmap

## Syntax

```ts
createImageBitmap(image: ImageBitmapSource): Promise<ImageBitmap>
createImageBitmap(image: ImageBitmapSource, sx: number, sy: number, sw: number, sh: number): Promise<ImageBitmap>
```

## Examples

### Cut a sprite sheet into frames

```ts
const sheet = await createImageBitmap(await (await fetch("assets/walk.png")).blob());
const frames = await Promise.all(
  Array.from({ length: 8 }, (_, i) => createImageBitmap(sheet, i * 64, 0, 64, 64)),
);
sheet.close();
```

### Decode a picked photo

A picked file is read off the UI thread, then decoded on it.

```ts
async function loadPhoto(file: File) {
  const bitmap = await createImageBitmap(file);
  photo.value = { bitmap, width: bitmap.width, height: bitmap.height };
}
```

## Edge cases

- A crop rectangle with zero or negative width or height rejects with a `RangeError`. Parts of the rectangle outside the source are transparent.
- A revoked `blob:` URL or bytes that do not decode reject with a `TypeError`.
- A path string such as `"assets/logo.png"` is read from the app's files.

## Limitations

- The options argument (`resizeWidth`, `resizeHeight`, `imageOrientation`, `premultiplyAlpha` and the rest) is ignored. Scale with `drawImage` on an `OffscreenCanvas`.
- Images are decoded on the UI thread. A picked file and a `blob:` URL are read off it; a Blob in memory, an `ArrayBuffer` or an `<img>` is read on it too.

## Types

### ImageBitmapSource

```ts
type ImageBitmapSource = HTMLImageElement | HTMLCanvasElement | ImageBitmap | OffscreenCanvas | ImageData | Blob;
```

## Related

- [ImageBitmap](image-bitmap.md)
