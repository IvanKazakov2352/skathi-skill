# document.fullscreenElement

> Reads the element that is fullscreen, or `null`.

Source: https://skathi.land/window-api/fullscreen-element/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/fullscreenElement

## Syntax

```ts
readonly document.fullscreenElement: Element | null
```

## Behavior

- It is `null` when the window is fullscreen through `appWindow.setFullscreen(true)`.
- It becomes `null` when the OS takes the main window out of fullscreen, as the macOS green button does.

## Examples

### Toggle fullscreen for a viewer

```ts
export function toggleFullscreen(viewer: HTMLElement) {
  if (document.fullscreenElement === viewer) return document.exitFullscreen();
  return viewer.requestFullscreen();
}
```

## Related

- [Element.requestFullscreen()](request-fullscreen.md)
- [document.exitFullscreen()](exit-fullscreen.md)
- [appWindow.isFullscreen()](is-fullscreen.md)
