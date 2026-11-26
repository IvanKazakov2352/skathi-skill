# [SkBackdropReach]

> A length parameter that bounds how far outside its quad the effect reads the backdrop.

Source: https://skathi.land/shaders/sk-backdrop-reach/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkLength] [SkBackdropReach] [SkDefault("12")] float depth;
```

## Behavior

- The renderer then copies and blurs only the drawn quad grown by it, instead of the whole window. A read beyond it is clamped to that edge.
- Implies `[SkBackdrop]`. At most one per effect.
