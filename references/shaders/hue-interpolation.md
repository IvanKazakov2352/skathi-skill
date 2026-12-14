# HueInterpolation

> How `Color.mix` interpolates a hue, as in CSS `color-mix(in oklch shorter hue, ...)`.

Source: https://skathi.land/shaders/hue-interpolation/

- Kind: Enum (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

enum HueInterpolation { Shorter, Longer, Increasing, Decreasing, }
```

## Behavior

- Half turns stay as CSS leaves them: `Shorter` from 0° to 180° goes up, from 180° to 0° goes down.

## Related

- [Color.mix](color-mix.md)
