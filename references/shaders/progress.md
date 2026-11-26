# progress

> 0..1 through `duration` seconds that began at `start`: 0 before, 1 after.

Source: https://skathi.land/shaders/progress/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float progress(float time, float start, float duration);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `time` | `float` | Now: `input.time`. |
| `start` | `float` | When it began, on the effect clock: a `[SkAnimatedFor]` field or a `[SkPointerTimes]` component. |
| `duration` | `float` | Seconds; 0 or less steps from 0 to 1 at `start`. |

## Behavior

- Pass the result through an easing: `CubicBezier.easeOut().at(progress(input.time, clickedAt, 0.4))`.

## Related

- [[SkAnimatedFor]](sk-animated-for.md)
- [[SkPointerTimes]](sk-pointer-times.md)
- [attackHoldRelease](attack-hold-release.md)
