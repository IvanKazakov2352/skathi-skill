# Range

> A fragment of the document between two boundary points.

Source: https://skathi.land/web-platform/range/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Range

## Examples

### Select a whole message from script

A selection set from script is painted and reads back like one made with the mouse.

```ts
export function selectMessage(message: HTMLElement) {
  const range = document.createRange();
  range.selectNodeContents(message);
  const selection = getSelection()!;
  selection.removeAllRanges();
  selection.addRange(range);
}
```

## Limitations

- A `Range` is static: DOM changes after it was set do not move its boundaries.
- `getClientRects()` and `getBoundingClientRect()` return element boxes, not the boxes of the selected glyphs.

## Related

- [Selection](selection.md)
