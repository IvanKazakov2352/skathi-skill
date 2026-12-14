# [SkQuality]

> A host-written float: 0 for full detail, 1 for reduced, 2 for minimal. Declaring it opts an effect into adaptive quality and animation cadence.

Source: https://skathi.land/shaders/sk-quality/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkQuality]
```

## Behavior

- The tier follows CPU pressure and the power profile, or the element's `effect-quality`. See [Adaptive effects](../guides/adaptive-effects.md).

## Examples

### Usage

```slang
[SkQuality] float quality;
```
