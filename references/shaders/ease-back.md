# easeInBack

> Pulls back past the start (about −0.1) before going, and its out and in-out forms.

Source: https://skathi.land/shaders/ease-back/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float easeInBack(float t);
float easeOutBack(float t);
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
