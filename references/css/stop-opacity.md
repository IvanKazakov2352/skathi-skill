# stop-opacity

> Sets the opacity of an SVG gradient stop.

Source: https://skathi.land/css/stop-opacity/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stop-opacity

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0.5` | Supported | 0.6.0 |  |
| `50%` | Supported | 0.6.0 |  |

## Examples

### Fade a gradient stop

```css
.icon stop { stop-opacity: 50%; }
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.
