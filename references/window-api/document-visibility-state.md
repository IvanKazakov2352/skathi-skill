# document.visibilityState / hidden

> Reads whether the main window can be seen: shown, or hidden, minimized or covered.

Source: https://skathi.land/window-api/document-visibility-state/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: partial since 0.3.0, Linux: partial since 0.3.0
- MDN: https://developer.mozilla.org/docs/Web/API/Document/visibilityState

## Syntax

```ts
readonly document.visibilityState: "visible" | "hidden"
readonly document.hidden: boolean
```

## Behavior

- On Windows, the page is hidden while the window is hidden, minimized, on another virtual desktop, or fully covered by other windows. A shown window in the background stays visible. A fully covered window is hidden even while it has the focus, and every window is hidden while the system has turned the display off.
- On macOS and Linux, the page is hidden while the window is hidden or minimized.
- It is set before the app's code runs.
- While hidden, `requestAnimationFrame` callbacks do not run and animations pause.
- On Windows, set `SK_OCCLUSION=0` to stop treating a covered window as hidden.

## Examples

### Pause a live chart while nobody can see it

```ts
export function liveChart(poll: () => void) {
  let timer = 0;
  const sync = () => {
    clearInterval(timer);
    if (!document.hidden) timer = setInterval(poll, 1000);
  };
  sync();
  document.addEventListener("visibilitychange", sync);
}
```

## Limitations

- On macOS and Linux, a window that is covered or on another desktop stays `visible`.
- On Linux under Wayland, the page is always `visible`: the compositor reports neither minimized nor hidden.

## Related

- [visibilitychange](event-visibilitychange.md)
- [appWindow.isVisible()](is-visible.md)
- [appWindow.isMinimized()](is-minimized.md)
- [appWindow.hide()](hide.md)
