# attackHoldRelease

> An envelope from `start`: 0 to 1 linearly over `attack` seconds, 1 for `hold`, back to 0 over `release`, then 0. Ease each phase by passing the result through an easing.

Source: https://skathi.land/shaders/attack-hold-release/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float attackHoldRelease(float time, float start, float attack, float hold, float release);
```

## Behavior

- The ramps are linear; ease the result (`easeOutCubic(env)`) for a curved one. A phase of 0 seconds is a jump.

## Related

- [progress](progress.md)
