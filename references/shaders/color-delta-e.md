# Color.deltaEOK

> Colour differences: ΔE OK (Euclidean in OKLab) and CIEDE2000 (in D50 Lab), as CSS Color 4 defines them.

Source: https://skathi.land/shaders/color-delta-e/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float deltaEOK(Color other);     // about 0.02 is just noticeable
float deltaE2000(Color other);   // about 2 is just noticeable
```

## Behavior

- `deltaEOK` is cheap and is what CSS gamut mapping uses. `deltaE2000` is the industry metric; it is several times the arithmetic.
- colord's `delta()` is CIEDE2000 divided by 100.
