# [SkAnimatedFor]

> Every component is a time on the effect clock; the window repaints until `seconds` after the latest.

Source: https://skathi.land/shaders/sk-animated-for/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkAnimatedFor(float seconds)]
```

| Parameter | Type | Description |
| --- | --- | --- |
| `seconds` | `float` | How long after each time the effect keeps repainting. |

## Behavior

- Hand the effect the time something started rather than rewriting an age every frame.

## Examples

### Usage

```slang
[SkAnimatedFor(0.6)] float4 started;
```
