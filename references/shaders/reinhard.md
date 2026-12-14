# Reinhard

> `x / (1 + x)`: 0..inf to 0..1, never reaching 1.

Source: https://skathi.land/shaders/reinhard/

- Kind: Struct (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

struct Reinhard : ITone
{
    __init();
    float at(float x);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float` | Scene light, 1.0 at SDR white; below 0 counts as 0. |

Returns: 0..1, 0.5 at SDR white.

## Related

- [ReinhardExtended](reinhard-extended.md)
- [ITone](i-tone.md)
