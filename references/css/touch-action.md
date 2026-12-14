# touch-action

> Sets which touch gestures, such as panning or pinch-zoom, the browser handles on an element.

Source: https://skathi.land/css/touch-action/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/touch-action

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `manipulation` | Supported | 0.2.0 |  |
| `pan-x pinch-zoom` | Supported | 0.2.0 |  |
| `pan-left pan-y` | Supported | 0.2.0 |  |

## Examples

### Reserve touch gestures for a drawing canvas

A finger dragged across it scrolls nothing and keeps its pointer events: no `pointercancel` arrives.

```css
.sketch-area {
  width: 100%;
  height: 480px;
  touch-action: none;
}
```

### Let a horizontal slider take sideways drags and leave vertical ones to the page

```css
.slider {
  touch-action: pan-y;
}
```

## Edge cases

- Takes `auto`, `none`, `manipulation`, or any of `pan-x` (or `pan-left`, `pan-right`), `pan-y` (or `pan-up`, `pan-down`) and `pinch-zoom` together. Anything else is dropped with an advisory.
- It does not inherit, but the value that counts is the intersection along the ancestors: an element allows a pan only if it and every ancestor up to its scroll container do, and a pinch only if every ancestor up to the root does. Panning is allowed again inside a scroll container.
- With several fingers down, each one's value is intersected for the whole touch sequence.
- A direction pan value (`pan-left`, `pan-up`, …) names the way the content scrolls: `pan-up` lets a pan start with the finger moving down. Once a pan has started it can reverse.
- A pan whose direction is not allowed is not started: the finger's pointer events go on.
- `<input type=range>` has `touch-action: pan-y` by default, so its thumb follows a finger moving sideways.
- `touch-action` decides nothing about a long press: that still fires `contextmenu`.
- `inherit` takes the parent's value. `revert` and `revert-layer` are not modelled: the declaration is dropped and the value from earlier rules stays, which is the user agent's (`pan-y` on a range input) unless another author rule set one.
- `getComputedStyle()` reports it in the grammar's order, `pan-x pan-y pinch-zoom` as `manipulation`.

## Limitations

- Touch input reaches the host on Windows and on Linux under Wayland; macOS has no touch input, and the trackpad and the wheel ignore `touch-action`.
- There is no double-tap zoom, so `manipulation` behaves as `auto`.
- It applies to non-replaced inline elements too, which the spec leaves out.
