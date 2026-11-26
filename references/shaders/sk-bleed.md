# [SkBleed]

> A length parameter that dilates the drawn quad, giving an outer glow somewhere to land.

Source: https://skathi.land/shaders/sk-bleed/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkLength] [SkBleed] [SkDefault("12")] float radius;
```

## Behavior

- At most one per effect. `input.bleed` is its resolved value, and `input.local` runs outside 0..1 in the bleed.
