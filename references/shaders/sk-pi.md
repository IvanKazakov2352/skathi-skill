# SK_PI

> π and 2π (`SK_TAU`, one turn in radians) as `float` constants.

Source: https://skathi.land/shaders/sk-pi/

- Kind: Type (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.math;

static const float SK_PI;    // 3.14159265358979
static const float SK_TAU;   // 6.28318530717959
```

## Behavior

- Prefixed so they never clash with a `PI` an effect declares for itself: Slang reports a name that two imports both declare as ambiguous.
