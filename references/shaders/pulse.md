# pulse

> A smooth 0..1..0 bump `width` seconds wide at the start of every `period`; 0 between bumps.

Source: https://skathi.land/shaders/pulse/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float pulse(float time, float period, float width);
```

## Behavior

- Rises over `width / 2` and falls over `width / 2`, each a smoothstep. A width of 0 never fires.

## Related

- [loop](loop.md)
