# pointer-events

> Sets whether an element can be the target of pointer events.

Source: https://skathi.land/css/pointer-events/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/pointer-events

## Behavior

- Only `none` and `auto`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `visiblePainted` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Let clicks pass through a drop hint

The hint covers the zone but every press lands on the content under it.

```css
.drop-zone {
  position: relative;
}
.drop-zone .drop-hint {
  position: absolute;
  inset: 0;
  background-color: rgb(26 115 232 / 0.08);
  pointer-events: none;
}
```

### Make a layer click-through except for its card

```css
.notification-layer {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.notification-layer .card {
  pointer-events: auto;
}
```

## Edge cases

- `pointer-events` inherits: `auto` on a descendant of a `none` element makes that descendant a target again.
- A `none` element still matches `:hover` and gets `mouseenter` while one of its `pointer-events: auto` descendants is under the pointer.
- `document.elementFromPoint()` and `document.elementsFromPoint()` skip `pointer-events: none` elements.
- An element with `pointer-events: none` never matches `:active`, and a text field with it takes no press at all.
- Values other than `auto` and `none`, such as SVG's `visiblePainted`, are dropped with an advisory.
