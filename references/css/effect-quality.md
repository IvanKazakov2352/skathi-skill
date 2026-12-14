# effect-quality

> Selects the quality tier of a shader on this element.

Source: https://skathi.land/css/effect-quality/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- The default `auto` follows pressure, power scheme and available battery information. The property applies to effects declaring `[SkQuality]`.
- See [adaptive effects](../guides/adaptive-effects.md) for the tier policy and shader code.
- Local quality for a shader declaring [SkQuality].

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.7.0 |  |
| `full` | Supported | 0.7.0 |  |
| `reduced` | Supported | 0.7.0 |  |
| `minimal` | Supported | 0.7.0 |  |

## Examples

### Keep an animated texture inexpensive

The built-in noise effect uses one monochrome sample at reduced quality. Its animation clock advances up to 30 times per second.

```css
.grain {
  --shading: noise(0.25, 2px, 20);
  effect-quality: reduced;
}
```

## Edge cases

- A cross-fade applies the element's quality to both shaders if they declare the slot.

## Related

- [--shading](shading.md)
- [@media (currently-compute-pressure)](media-currently-compute-pressure.md)
- [@media (currently-power-scheme)](media-currently-power-scheme.md)
