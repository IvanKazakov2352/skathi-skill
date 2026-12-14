# Spring

> A spring from 0 to rest at 1, by perceptual `duration` and `bounce`. `at` takes seconds, not progress.

Source: https://skathi.land/shaders/spring/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

struct Spring : IEasing
{
    float duration;
    float bounce;
    __init(float duration, float bounce = 0.0);
    /// The damping ratio: 1 - bounce for bounce >= 0, 1 / (1 + bounce) below.
    float dampingRatio();
    float at(float seconds);
}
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
