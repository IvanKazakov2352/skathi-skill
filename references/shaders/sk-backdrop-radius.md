# [SkBackdropRadius]

> A length parameter that is the radius the backdrop is blurred to before the effect samples it.

Source: https://skathi.land/shaders/sk-backdrop-radius/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkLength] [SkBackdropRadius] [SkDefault("14")] float radius;
```

## Behavior

- Implies `[SkBackdrop]`. At most one per effect. `rawBackdropAt` still reads the unblurred snapshot.
