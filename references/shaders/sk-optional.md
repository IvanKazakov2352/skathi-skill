# [SkOptional]

> The CSS argument may be left out; matching is positional but type-directed.

Source: https://skathi.land/shaders/sk-optional/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkOptional] float value;
```

## Behavior

- An optional parameter must differ in CSS type from the one after it, or `ripple(1)` would be ambiguous; the compiler refuses the effect otherwise.
- Not allowed on a bare `float2`..`float4`, which spreads over several CSS arguments.
