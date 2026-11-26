# currentColor

> Uses the element's `color` value as a color in another property.

Source: https://skathi.land/css/keyword-currentcolor/

- Kind: Feature (Color)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value

## Examples

### Make an icon button's border and icon follow its text color

```css
.icon-button {
  color: #656d76;
  border: 1px solid currentColor;
}

.icon-button.danger {
  color: #cf222e;
}

.icon-button svg {
  fill: currentColor;
}
```

### Tint a badge's background from its text color

```css
.badge {
  color: #1a7f37;
  background-color: color-mix(in srgb, currentColor 12%, transparent);
}

.badge.warning {
  color: #9a6700;
}
```

## Edge cases

- In the `color` property itself, `currentColor` is the parent's color, so `color: currentColor` acts as `inherit`.
- Inside `color-mix()` and relative colors it resolves per element, and the result follows when the element's `color` changes.
- `text-decoration-color: currentColor` logs an advisory. Leave the property unset instead: the line then takes the text color.

## Limitations

- Not supported inside `box-shadow`.

## Related

- [color](color.md)
- [box-shadow](box-shadow.md)
