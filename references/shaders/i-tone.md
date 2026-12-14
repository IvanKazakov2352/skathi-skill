# ITone

> A tone curve: scene light (0..inf) in, display light out.

Source: https://skathi.land/shaders/i-tone/

- Kind: Interface (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

interface ITone
{
    float at(float x);
}
```

## Behavior

- Apply one to a colour with `perChannel` or `byLuminance`; both specialise at compile time.
- Curves take straight light: divide a premultiplied colour by its alpha first.

## Related

- [perChannel](tone-per-channel.md)
- [Reinhard](reinhard.md)
- [AcesFitted](aces-fitted.md)
