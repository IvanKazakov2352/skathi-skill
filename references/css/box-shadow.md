# box-shadow

> Adds shadows around or inside an element's box.

Source: https://skathi.land/css/box-shadow/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/box-shadow

## Behavior

- Several shadows, `inset`, spread and `none` are supported. The color defaults to `currentColor`.
- Shadow lists interpolate shadow by shadow, the shorter list padded with transparent shadows; a pair where only one is `inset` snaps.
- Use a color or currentColor instead of a system color.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `0 2px 4px red` | Supported | 0.2.0 |  |
| `1px 2px` | Supported | 0.2.0 |  |
| `inset 0 0 0 2px currentColor` | Supported | 0.2.0 |  |
| `0 1px CanvasText` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Lift a card off the page

```css
.card {
  border-radius: 12px;
  background: #ffffff;
  box-shadow:
    0 1px 2px rgb(0 0 0 / 0.06),
    0 8px 24px rgb(0 0 0 / 0.12);
}
```

### Draw a two-color focus ring

A zero-blur shadow with spread draws a ring that follows `border-radius` and takes no layout space.

```css
.search:focus-visible {
  box-shadow:
    0 0 0 2px #ffffff,
    0 0 0 4px #3b82f6;
}
```

### Press a button in with an inset shadow

```css
.toggle {
  background: #27272a;
}
.toggle:active {
  box-shadow: inset 0 2px 4px rgb(0 0 0 / 0.5);
}
```

## Edge cases

- A shadow written without a color is a `currentColor` shadow, so it is dropped with an advisory; the other shadows in the list still draw.
- Inside a color function, `currentColor` resolves: `0 0 0 2px color-mix(in srgb, currentColor 40%, transparent)` draws.
- An outer shadow is cut out of the border box: under a transparent box, a spread shadow is a ring, not a filled rectangle.
- `box-shadow: none` in a later rule cancels every shadow from earlier rules.
- `box-shadow` does not transition; it snaps to the new value.

## Limitations

- A list of more than six shadows snaps instead of animating.

## Related

- [text-shadow](text-shadow.md)
- [currentColor](keyword-currentcolor.md)
