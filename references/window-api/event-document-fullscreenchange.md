# fullscreenchange (element)

> Fires on an element when it enters or leaves fullscreen, and bubbles to the document.

Source: https://skathi.land/window-api/event-document-fullscreenchange/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/fullscreenchange_event

## Syntax

```ts
element.addEventListener("fullscreenchange", (event: Event) => void)
```

## Behavior

- It fires once the layout matches the new state. If the element has left the page, it fires on the document.
- It does not fire for `appWindow.setFullscreen()`.

## Examples

### Swap the fullscreen button label

```ts
export function syncButton(player: HTMLElement, button: HTMLButtonElement) {
  player.addEventListener("fullscreenchange", () => {
    button.textContent = document.fullscreenElement === player ? "Exit fullscreen" : "Fullscreen";
  });
}
```

## Related

- [Element.requestFullscreen()](request-fullscreen.md)
- [document.exitFullscreen()](exit-fullscreen.md)
- [fullscreenchange (appWindow)](event-fullscreenchange.md)
