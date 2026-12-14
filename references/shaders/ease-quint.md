# easeInQuint

> Quintic: t⁵, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-quint/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// t⁵.
float easeInQuint(float t);
/// 1 − (1 − t)⁵.
float easeOutQuint(float t);
/// Quint in, then out.
float easeInOutQuint(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
