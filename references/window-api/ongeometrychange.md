# navigator.windowControlsOverlay.ongeometrychange

> A handler property called when the title bar area changes.

Source: https://skathi.land/window-api/ongeometrychange/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WindowControlsOverlay/geometrychange_event

## Syntax

```ts
navigator.windowControlsOverlay.ongeometrychange: ((event: Event) => unknown) | null
```

## Behavior

- It runs before the listeners added with `addEventListener`.

## Examples

### Log title bar changes while debugging

```ts
navigator.windowControlsOverlay.ongeometrychange = () => {
  console.debug("titlebar", navigator.windowControlsOverlay.getTitlebarAreaRect());
};
```

## Related

- [geometrychange](event-geometrychange.md)
