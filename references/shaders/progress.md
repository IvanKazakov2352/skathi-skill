# progress

> 0..1 progress through `duration` seconds that began at `start`: 0 before, 1 after. A duration of 0 or less steps from 0 to 1 at `start`.

Source: https://skathi.land/shaders/progress/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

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
