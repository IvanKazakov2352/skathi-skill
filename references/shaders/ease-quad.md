# easeInQuad

> Quadratic: t², and its out and in-out forms.

Source: https://skathi.land/shaders/ease-quad/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// t².
float easeInQuad(float t);
/// 1 − (1 − t)².
float easeOutQuad(float t);
/// Quad in, then out, meeting at 0.5.
float easeInOutQuad(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
