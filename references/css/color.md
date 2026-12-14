# color

> Sets the color of an element's text and the value of `currentColor`.

Source: https://skathi.land/css/color/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.2.0 |  |
| `oklch(70% 0.1 200)` | Supported | 0.2.0 |  |
| `light-dark(black, white)` | Supported | 0.2.0 |  |

## Examples

### Theme text with custom properties

```css
:root {
  --text: #1f2328;
  --text-muted: #656d76;
}

@media (prefers-color-scheme: dark) {
  :root {
    --text: #e6edf3;
    --text-muted: #8d96a0;
  }
}

body {
  color: var(--text);
}

.caption {
  color: var(--text-muted);
}
```

### Fade a navigation link's color on hover

```css
.nav-link {
  color: #656d76;
  transition: color 120ms ease-out;
}

.nav-link:hover {
  color: #0969da;
}
```

## Edge cases

- `color: currentColor` behaves as `inherit`.
- `getComputedStyle(el).color` returns `rgb(r, g, b)`, or `rgba(r, g, b, a)` with the alpha rounded to two decimals, whatever color syntax you wrote.
- A value that does not resolve to a color, such as a system color, logs an advisory, and the element keeps its inherited color.

## Related

- [currentColor](keyword-currentcolor.md)
