# easeInSine

> A quarter of a sine wave, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-sine/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// 1 − cos(t·π/2).
float easeInSine(float t);
/// sin(t·π/2).
float easeOutSine(float t);
/// (1 − cos(t·π)) / 2.
float easeInOutSine(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
