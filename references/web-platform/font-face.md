# FontFace

> A font face loaded from a URL or binary data, for use in the document.

Source: https://skathi.land/web-platform/font-face/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/FontFace
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-tree/src/font_api.rs)

## Syntax

```ts
interface FontFace {
    readonly family: string;
    readonly status: string;
    readonly unicodeRange: string;
    readonly loaded: Promise<FontFace>;
    load(): Promise<FontFace>;
}
new FontFace(family: string, source: string | ArrayBuffer): FontFace
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Writable properties | `style`, `weight`, `stretch`, `display`, `variant`, `featureSettings`, `variationSettings`, `ascentOverride`, `descentOverride`, `lineGapOverride` |

## Examples

### Preview a font file the user picked

```ts
export async function previewFont(file: File, sample: HTMLElement) {
  const face = new FontFace("Preview Font", await file.arrayBuffer());
  await face.load();
  document.fonts.add(face);
  sample.style.fontFamily = "'Preview Font', sans-serif";
}
```

### Load a display face from the app bundle on demand

```ts
const headline = new FontFace("Headline", "url(/fonts/headline.woff2)", { weight: "700" });

export async function useHeadlineFont() {
  if (headline.status === "unloaded") document.fonts.add(await headline.load());
}
```

## Edge cases

- A face made from an `ArrayBuffer` starts in `"loading"` and loads without a network round trip.
- A URL that does not exist rejects `load()` with a `NetworkError`, and `status` becomes `"error"`.
- `local()` sources are not consulted; `sk dev` logs an advisory.

## Related

- [document.fonts](document-fonts.md)
