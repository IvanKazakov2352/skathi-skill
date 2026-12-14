# scrollbar-color

> Sets the colors of an element's scrollbar thumb and track.

Source: https://skathi.land/css/scrollbar-color/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scrollbar-color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `red blue` | Supported | 0.2.0 |  |

## Examples

### Match scrollbars to a dark log panel

```css
.log-panel {
  overflow: auto;
  background-color: #1f1f1f;
  scrollbar-color: #5f6368 transparent;
}
```

### Tint scrollbars from a theme token

```css
:root {
  --muted-foreground: 240 5% 64%;
}
.sheet-body {
  overflow-y: auto;
  scrollbar-color: hsl(var(--muted-foreground) / 0.35) transparent;
}
```

## Edge cases

- Without `scrollbar-color`, the thumb is the element's `color` at 32% opacity, and 62% while hovered or dragged. With it, the thumb and track keep the declared colours in every state.
- It takes exactly two colours, thumb then track, or `auto`. A single colour is dropped with an advisory.
- `currentColor`, including inside `color-mix()`, resolves against the element's computed `color`.

## Related

- [scrollbar-width](scrollbar-width.md)
