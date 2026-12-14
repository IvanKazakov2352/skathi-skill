# [SkOptional]

> The CSS argument may be left out; matching is positional but type-directed.

Source: https://skathi.land/shaders/sk-optional/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkOptional]
```

## Behavior

- An optional parameter must differ in CSS type from the one after it, or `ripple(1)` would be ambiguous; the compiler refuses the effect otherwise.
- Not allowed on a bare `float2`..`float4`, which spreads over several CSS arguments.

## Examples

### Usage

```slang
[SkOptional] float value;
```
