# [SkAnimatedFor]

> Every component is a time on the effect clock; the window repaints until `seconds` after the latest.

Source: https://skathi.land/shaders/sk-animated-for/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkAnimatedFor(0.6)] float4 started;
```

| Parameter | Type | Description |
| --- | --- | --- |
| `seconds` | `float` | How long after each time the effect keeps repainting. |

## Behavior

- Hand the effect the time something started rather than rewriting an age every frame.
