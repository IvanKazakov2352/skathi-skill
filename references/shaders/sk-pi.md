# SK_PI

> π and 2π (`SK_TAU`, one turn in radians) as `float` constants.

Source: https://skathi.land/shaders/sk-pi/

- Kind: Constant (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.math;

/// π.
static const float SK_PI = 3.14159265358979;
/// 2π, one turn in radians.
static const float SK_TAU = 6.28318530717959;
```

## Behavior

- Prefixed so they never clash with a `PI` an effect declares for itself: Slang reports a name that two imports both declare as ambiguous.
