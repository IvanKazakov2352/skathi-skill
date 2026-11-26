# Color.grayscale

> The grey of the same HSL lightness, as colord's `grayscale()`.

Source: https://skathi.land/shaders/color-grayscale/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color grayscale();
```

## Behavior

- This keeps HSL lightness, not luminance: a saturated blue turns a lighter grey than its luminance. For a luminance grey use `Color.fromLinear(float3(c.luminance()))`.
