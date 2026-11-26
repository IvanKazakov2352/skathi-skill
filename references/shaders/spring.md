# Spring

> A spring from 0 to rest at 1, by perceptual `duration` and `bounce`. `at` takes seconds, not progress.

Source: https://skathi.land/shaders/spring/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Spring(float duration, float bounce = 0.0);
float at(float seconds);
float dampingRatio();
```

| Parameter | Type | Description |
| --- | --- | --- |
| `duration` | `float` | Seconds: the period of the undamped spring (SwiftUI's `response`). |
| `bounce` (optional) | `float` | −1..1: 0 is critically damped, 0.3 a light overshoot, 1 never settles, below 0 overdamped. Default: `0.0`. |

## Behavior

- Mass 1, stiffness (2π / duration)², damping ratio `1 − bounce` (or `1 / (1 + bounce)` below 0), started at rest: the closed-form solution, the same at any frame rate.
- It settles visibly within about `duration` for a bounce of 0.3 or less.

## Related

- [IEasing](i-easing.md)
- [progress](progress.md)
