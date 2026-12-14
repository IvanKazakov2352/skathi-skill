# easeInBounce

> A ball bouncing to rest, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-bounce/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// Bounces up to 1 from below, like a ball dropped in reverse.
float easeInBounce(float t);
/// Falls to 1 and bounces three times, each lower.
float easeOutBounce(float t);
/// Bounce in, then out.
float easeInOutBounce(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
