# easeInExpo

> Exponential: 2^(10t − 10), and its out and in-out forms.

Source: https://skathi.land/shaders/ease-expo/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// 2^(10t − 10), exactly 0 at 0.
float easeInExpo(float t);
/// 1 − 2^(−10t), exactly 1 at 1.
float easeOutExpo(float t);
/// Expo in, then out; exactly 0 and 1 at the ends.
float easeInOutExpo(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.
- The ends are exactly 0 and 1, not the formula's 2⁻¹⁰.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
