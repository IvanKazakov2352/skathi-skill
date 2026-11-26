# pingPong

> 0 to 1 over `period` seconds, back over the next: `animation-direction: alternate` as a triangle wave.

Source: https://skathi.land/shaders/ping-pong/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float pingPong(float time, float period);
```

## Behavior

- Ease it for a smooth turn: `easeInOutSine(pingPong(input.time, 1.2))`.

## Related

- [loop](loop.md)
