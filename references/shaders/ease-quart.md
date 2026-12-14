# easeInQuart

> Quartic: t⁴, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-quart/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// t⁴.
float easeInQuart(float t);
/// 1 − (1 − t)⁴.
float easeOutQuart(float t);
/// Quart in, then out.
float easeInOutQuart(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
