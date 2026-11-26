# Color.saturate

> HSL saturation raised by `amount` (0..1); `desaturate` lowers it. A grey stays grey.

Source: https://skathi.land/shaders/color-saturate/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color saturate(float amount);
Color desaturate(float amount);
```
