# stop-color

> Sets the color of an SVG gradient stop.

Source: https://skathi.land/css/stop-color/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stop-color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.6.0 |  |
| `currentColor` | Supported | 0.6.0 |  |

## Examples

### Color a gradient stop from a theme

```css
.icon stop { stop-color: var(--accent, #34c759); }
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.
