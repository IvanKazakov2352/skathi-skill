# [SkBackdropReach]

> A length parameter that bounds how far outside its quad the effect reads the backdrop.

Source: https://skathi.land/shaders/sk-backdrop-reach/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkBackdropReach]
```

## Behavior

- The renderer then copies and blurs only the drawn quad grown by it, instead of the whole window. A read beyond it is clamped to that edge.
- Implies `[SkBackdrop]`. At most one per effect.

## Examples

### Usage

```slang
[SkLength] [SkBackdropReach] [SkDefault("12")] float depth;
```
