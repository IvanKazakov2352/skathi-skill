# touch-action

> Sets which touch gestures, such as panning or pinch-zoom, the browser handles on an element.

Source: https://skathi.land/css/touch-action/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/touch-action

## Examples

### Reserve touch gestures for a drawing canvas

```css
.sketch-area {
  width: 100%;
  height: 480px;
  touch-action: none;
}
```

## Edge cases

- It is accepted without an advisory, and `CSS.supports("touch-action", "none")` returns `true`.

## Limitations

- Accepted, but the host does not deliver touch input yet.
