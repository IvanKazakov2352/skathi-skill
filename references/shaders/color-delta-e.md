# Color.deltaEOK

> Colour differences: ΔE OK (Euclidean in OKLab) and CIEDE2000 (in D50 Lab), as CSS Color 4 defines them.

Source: https://skathi.land/shaders/color-delta-e/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// ΔE OK (CSS Color 4 `deltaEOK`): Euclidean distance in OKLab. About 0.02 is just noticeable.
float deltaEOK(Color other);
/// CIEDE2000 (CSS Color 4 `deltaE2000`) in D50 Lab. About 2 is just noticeable.
float deltaE2000(Color other);
```

## Behavior

- `deltaEOK` is cheap and is what CSS gamut mapping uses. `deltaE2000` is the industry metric; it is several times the arithmetic.
- colord's `delta()` is CIEDE2000 divided by 100.
