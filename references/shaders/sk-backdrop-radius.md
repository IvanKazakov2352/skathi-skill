# [SkBackdropRadius]

> This length parameter is the radius the backdrop is blurred to before `input.backdrop` is sampled. Implies `[SkBackdrop]`. At most one per effect.

Source: https://skathi.land/shaders/sk-backdrop-radius/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkBackdropRadius]
```

## Behavior

- Implies `[SkBackdrop]`. At most one per effect. `rawBackdropAt` still reads the unblurred snapshot.

## Examples

### Usage

```slang
[SkLength] [SkBackdropRadius] [SkDefault("14")] float radius;
```
