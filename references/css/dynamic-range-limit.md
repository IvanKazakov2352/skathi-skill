# dynamic-range-limit

> Limits how bright high dynamic range (HDR) content in an element may be.

Source: https://skathi.land/css/dynamic-range-limit/

- Kind: Property (Color)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/dynamic-range-limit

## Behavior

- Parsed, computed and inherited; `getComputedStyle(el).dynamicRangeLimit` reads it, with a mix written as `dynamic-range-limit-mix()`.
- An `<sk-surface>` producer reads it from `SurfaceInfo::dynamic_range_limit`, and `SurfaceInfo::content_headroom()` turns it into the brightest value a frame should reach on the surface's display, such as a video player's target peak.
- On Windows and macOS, a window on an HDR display shows an `<sk-surface>`'s half-float frames above SDR white, each element's clamped to the headroom its `dynamic-range-limit` allows (new in 0.4.0).

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `standard` | Supported | 0.4.0 | No brighter than SDR white. |
| `constrained` | Supported | 0.4.0 | Up to twice SDR white, one stop of headroom. |
| `no-limit` | Supported | 0.4.0 | The display's full headroom; the initial value. |
| `dynamic-range-limit-mix()` | Supported | 0.4.0 |  |

## Limitations

- It has no effect on `<video>`, images or the rest of the page, which are SDR.
- Linux windows draw SDR, so there only a surface's producer acts on it.
- Transitions and animations of it snap to the end value.

## Related

- [dynamic-range-limit-mix()](function-dynamic-range-limit-mix.md)
- [@media (dynamic-range)](media-dynamic-range.md)
