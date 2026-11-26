# [SkQuality]

> A host-written float: 0 for full detail, 1 for reduced, 2 for minimal; opts into adaptive quality.

Source: https://skathi.land/shaders/sk-quality/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkQuality] float quality;
```

## Behavior

- The tier follows CPU pressure and the power profile, or the element's `effect-quality`. See [Adaptive effects](../guides/adaptive-effects.md).
