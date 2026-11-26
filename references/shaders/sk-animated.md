# [SkAnimated]

> While this parameter is above 0 the effect is animated and the window keeps repainting.

Source: https://skathi.land/shaders/sk-animated/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkAnimated] [SkDefault("1")] float speed;
```

## Behavior

- Put it on the speed that multiplies `input.time`: the host integrates the speed per element, so a change of speed carries on from where the motion is.
- At most one per effect. Without one, the effect never repaints on its own.
