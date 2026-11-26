# change (MediaQueryList)

> Fires on a `MediaQueryList` when its query starts or stops matching.

Source: https://skathi.land/window-api/event-change/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/MediaQueryList/change_event

## Syntax

```ts
mediaQueryList.addEventListener("change", (event: MediaQueryListEvent) => void)
```

## Behavior

- Lists are re-evaluated after each window event and after a change of the CSS environment, such as the theme.
- It fires only when `matches` flips. `event.matches` and `event.media` are set.
- `onchange` and `addListener` work too.

## Examples

### Redraw a chart when the theme changes

It fires also when the app sets `appWindow.theme`.

```ts
export function followTheme(redraw: (dark: boolean) => void) {
  const dark = matchMedia("(prefers-color-scheme: dark)");
  redraw(dark.matches);
  dark.addEventListener("change", (e) => redraw(e.matches));
}
```

## Related

- [window.matchMedia()](match-media.md)
- [appWindow.theme](theme.md)
