# inverseSmoothstep

> The `x` in 0..1 whose `smoothstep(0, 1, x)` is `y`; `inverseSmootherstep` undoes `smootherstep`.

Source: https://skathi.land/shaders/inverse-smoothstep/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

/// The `x` in 0..1 whose `smoothstep(0, 1, x)` is `y` (y clamped to 0..1): the closed form, polished by one Newton step against the GPU's approximate `asin` and `sin`.
float inverseSmoothstep(float y);
/// The `x` in 0..1 whose `smootherstep(0, 1, x)` is `y` (y clamped to 0..1): eight safeguarded Newton steps from `inverseSmoothstep(y)`, within 1e-6.
float inverseSmootherstep(float y);
```

## Behavior

- `y` is clamped to 0..1. `inverseSmoothstep` is closed form polished by one Newton step; `inverseSmootherstep` takes eight safeguarded Newton steps from it, within 1e-6.

## Related

- [smootherstep](smootherstep.md)
