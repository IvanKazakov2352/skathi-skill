# easeInElastic

> A spring-like oscillation, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-elastic/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// A growing oscillation into 1; exactly 0 and 1 at the ends.
float easeInElastic(float t);
/// An oscillation settling at 1; exactly 0 and 1 at the ends.
float easeOutElastic(float t);
/// Elastic in, then out.
float easeInOutElastic(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `t` | `float` | Progress; clamped to 0..1. |

## Behavior

- The formulas of easings.net. `t` is clamped to 0..1, and 0 and 1 map to themselves.
- Overshoots 1 several times; use `Spring` for a physical one.

## Related

- [CubicBezier](cubic-bezier.md)
- [IEasing](i-easing.md)
