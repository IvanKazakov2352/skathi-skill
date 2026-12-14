# document.fonts

> The document's set of font faces, to add fonts and wait for them to load.

Source: https://skathi.land/web-platform/document-fonts/

- Kind: Property (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/fonts

## Syntax

```ts
readonly document.fonts: FontFaceSet
```

## Examples

### Measure text only after the fonts are in

```ts
export async function labelWidth(text: string, font = "14px Inter"): Promise<number> {
  await document.fonts.load(font, text);
  const ctx = document.createElement("canvas").getContext("2d")!;
  ctx.font = font;
  return ctx.measureText(text).width;
}
```

### Hold the first paint of a chart until fonts are ready

```ts
export async function drawWhenReady(draw: () => void) {
  await document.fonts.ready;
  draw();
}
```

## Edge cases

- Faces from `@font-face` rules are in the set from startup with status `"unloaded"`, and each loads when text first asks for it.
- `check()` and `load()` need a size in the font string: `check("Inter")` throws a `SyntaxError`, `check("16px Inter")` does not.
- A face whose `unicode-range` covers none of the text is not loaded for it.

## Related

- [FontFace](font-face.md)
