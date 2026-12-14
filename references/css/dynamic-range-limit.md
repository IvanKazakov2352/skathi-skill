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
- It also bounds the element's own colors above SDR white, those that compute to `color(srgb …)` or `color(srgb-linear …)`: text, backgrounds, gradients, borders, outlines, shadows, form controls and `currentColor` icons. `standard` paints them at SDR white and `no-limit` lets them reach as far as the display can. An element painted apart from its ancestors (fullscreen, a popup, a pop-out window, a context menu) takes the limit its ancestors in the document give it.
- A color is clipped per channel, so `color(srgb-linear 4 2 1)` under `constrained` paints as `color(srgb-linear 2 2 1)`, the way an 8-bit window clips at white.
- A page color does not switch the window to HDR: it shows above SDR white only while the window draws HDR, because [`appWindow.hdrOutput`](../window-api/hdr-output.md) asked for it or for a half-float `<sk-surface>`, and is plain SDR white otherwise.
- While the window draws HDR, the display's current headroom bounds everything in it, the page and `<sk-surface>` frames alike: when the system lowers it, as macOS does in a bright room or on battery, nothing is brighter than it allows.
- Bounds page colors above SDR white and `<sk-surface>` frames; images, effects and inline SVG not painted with `currentColor` stay at SDR white.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `standard` | Supported | 0.4.0 | No brighter than SDR white. |
| `constrained` | Supported | 0.4.0 | Up to twice SDR white, one stop of headroom. |
| `no-limit` | Supported | 0.4.0 | The display's full headroom; the initial value. |
| `dynamic-range-limit-mix()` | Supported | 0.4.0 |  |
| `dynamic-range-limit-mix(standard 30%, no-limit 70%)` | Supported | 0.4.0 |  |

## Limitations

- It has no effect on `<video>` and images, which are SDR.
- Inline SVG is rasterized in 8 bits and stays at SDR white, its shapes and paths included, unless every shape in it is painted with `currentColor`. Polychrome sprites and shader effects stay at SDR white too.
- Bounded by the window's live headroom but not by the element's limit: colors passed to a shader effect as parameters, a `filter` that brightens (`brightness(4)` lifts an SDR subtree after the limit), a snapshot of content painted under another element's limit (such as a view transition's), and the middle of an Oklab gradient between two stops within the limit, which can pass it.
- For page colors a `dynamic-range-limit-mix()` resolves against the most the display can show; for `<sk-surface>` frames, against its current headroom.
- Linux windows draw SDR, so there only a surface's producer acts on it.
- Transitions and animations of it snap to the end value.

## Related

- [dynamic-range-limit-mix()](function-dynamic-range-limit-mix.md)
- [@media (dynamic-range)](media-dynamic-range.md)
