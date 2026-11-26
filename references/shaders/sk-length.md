# [SkLength]

> The CSS argument is a `<length>`, multiplied by the device scale before it reaches the shader.

Source: https://skathi.land/shaders/sk-length/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkLength] float value;
```

## Behavior

- A length parameter and `input.px` are in the same units, device pixels, on every monitor.
