# Color.invert

> Each sRGB-encoded channel replaced by `1 - c`, as colord's `invert()`.

Source: https://skathi.land/shaders/color-invert/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color invert();
```

## Behavior

- An SDR operation: a channel above 1.0 turns negative.
