# attackHoldRelease

> An envelope from `start`: up to 1 over `attack` seconds, held for `hold`, back to 0 over `release`.

Source: https://skathi.land/shaders/attack-hold-release/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float attackHoldRelease(float time, float start, float attack, float hold, float release);
```

## Behavior

- The ramps are linear; ease the result (`easeOutCubic(env)`) for a curved one. A phase of 0 seconds is a jump.

## Related

- [progress](progress.md)
