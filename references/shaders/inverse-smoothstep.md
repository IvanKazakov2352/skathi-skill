# inverseSmoothstep

> The `x` in 0..1 whose `smoothstep(0, 1, x)` is `y`; `inverseSmootherstep` undoes `smootherstep`.

Source: https://skathi.land/shaders/inverse-smoothstep/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float inverseSmoothstep(float y);
float inverseSmootherstep(float y);
```

## Behavior

- `y` is clamped to 0..1. `inverseSmoothstep` is closed form polished by one Newton step; `inverseSmootherstep` takes eight safeguarded Newton steps from it, within 1e-6.

## Related

- [smootherstep](smootherstep.md)
