# pulse

> A smooth 0..1..0 bump `width` seconds wide at the start of every `period`; 0 between bumps.

Source: https://skathi.land/shaders/pulse/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float pulse(float time, float period, float width);
```

## Behavior

- Rises over `width / 2` and falls over `width / 2`, each a smoothstep. A width of 0 never fires.

## Related

- [loop](loop.md)
