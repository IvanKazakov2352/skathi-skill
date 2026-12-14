# pingPong

> 0 to 1 over `period`, back to 0 over the next, and again: a triangle wave, like a CSS animation with `animation-direction: alternate`.

Source: https://skathi.land/shaders/ping-pong/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float pingPong(float time, float period);
```

## Behavior

- Ease it for a smooth turn: `easeInOutSine(pingPong(input.time, 1.2))`.

## Related

- [loop](loop.md)
