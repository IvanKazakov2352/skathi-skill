# easeInBack

> Pulls back past the start (about −0.1) before going, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-back/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// Pulls back below 0 (about −0.1) before going to 1; Penner's overshoot 1.70158.
float easeInBack(float t);
/// Overshoots past 1 (about 1.1) and settles.
float easeOutBack(float t);
/// Back in, then out, with the overshoot scaled by 1.525.
float easeInOutBack(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.
- Penner's overshoot 1.70158; the in-out form scales it by 1.525.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
