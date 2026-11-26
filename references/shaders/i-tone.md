# ITone

> A tone curve as a value: `float at(float x)`, scene light in, display light out. `Reinhard`, `ReinhardExtended`, `Hable`, `AcesFitted` and `SoftClip` implement it.

Source: https://skathi.land/shaders/i-tone/

- Kind: Interface (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.tone;

interface ITone
{
    float at(float x);
};
```

## Behavior

- Apply one to a colour with `perChannel` or `byLuminance`; both specialise at compile time.
- Curves take straight light: divide a premultiplied colour by its alpha first.

## Related

- [perChannel](tone-per-channel.md)
- [Reinhard](reinhard.md)
- [AcesFitted](aces-fitted.md)
