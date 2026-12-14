# Color.invert

> Each sRGB-encoded channel replaced by `1 - c`; an HDR channel goes negative.

Source: https://skathi.land/shaders/color-invert/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
Color invert();
```

## Behavior

- An SDR operation: a channel above 1.0 turns negative.
