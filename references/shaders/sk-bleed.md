# [SkBleed]

> This length parameter DILATES the drawn quad by its value, giving an outer glow somewhere to land. At most one per effect.

Source: https://skathi.land/shaders/sk-bleed/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkBleed]
```

## Behavior

- At most one per effect. `input.bleed` is its resolved value, and `input.local` runs outside 0..1 in the bleed.

## Examples

### Usage

```slang
[SkLength] [SkBleed] [SkDefault("12")] float radius;
```
