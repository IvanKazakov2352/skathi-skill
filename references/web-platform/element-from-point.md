# elementFromPoint

> Returns the topmost element at a point in the viewport.

Source: https://skathi.land/web-platform/element-from-point/

- Kind: Method (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/elementFromPoint

## Behavior

- The DOM is Skathi's element tree, rendered natively.

## Examples

### Find the folder under a dragged file

Give the dragged ghost `pointer-events: none` so the lookup sees what is under it.

```ts
export function folderAt(e: PointerEvent): string | null {
  const hit = document.elementFromPoint(e.clientX, e.clientY);
  const folder = hit?.closest<HTMLElement>(".folder");
  return folder?.dataset.path ?? null;
}
```

### List every layer under a click for a debug overlay

```ts
addEventListener("click", (e: MouseEvent) => {
  if (!e.altKey) return;
  const stack = document.elementsFromPoint(e.clientX, e.clientY);
  console.table(stack.map((el) => ({ tag: el.tagName, id: el.id, class: el.className })));
});
```

## Edge cases

- Elements with `pointer-events: none` are skipped, by `elementFromPoint` and `elementsFromPoint` alike.
- A point outside the window returns `null`; `elementsFromPoint` returns an empty array.
- `elementsFromPoint` lists every box at the point, topmost first, down to the root.

## Related

- [Elements and attributes](elements-and-attributes.md)
- [getComputedStyle](get-computed-style.md)
- [scrollIntoView](scroll-into-view.md)
