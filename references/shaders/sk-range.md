# [SkRange]

> Inclusive clamp for a scalar parameter. Out-of-range CSS values are clamped WITH an advisory, never dropped. In a window.gpu shader it is a hint for tools on a scalar or vector field, per component; bounds on an integer field are whole numbers.

Source: https://skathi.land/shaders/sk-range/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkRange(float lo, float hi)]
```

## Examples

### Usage

```slang
[SkRange(0.0, 8.0)] float value;
```
