# Color.lighten

> HSL lightness raised by `amount` (0..1); `darken` lowers it. As colord, stopping at white and black.

Source: https://skathi.land/shaders/color-lighten/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color lighten(float amount);
Color darken(float amount);
```

## Behavior

- Works on the sRGB-encoded HSL lightness, so `lighten(0.1)` is what colord, Sass and CSS preprocessors do.
- The result stops at 0 and 1, but a lightness already outside them (an HDR colour) is not pulled back in.
- For a perceptually even step, change L in OKLCH instead: `Color.from<Oklch>(c.to<Oklch>() + float3(0.05, 0.0, 0.0), c.alpha)`.
