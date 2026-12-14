# ReinhardExtended

> Reinhard with a white point: `x (1 + x / white²) / (1 + x)`, 0 to 0 and `white` to exactly 1; light above `white` goes above 1. `white` > 0.

Source: https://skathi.land/shaders/reinhard-extended/

- Kind: Struct (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

struct ReinhardExtended : ITone
{
    float white;
    __init(float white);
    float at(float x);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `white` | `float` | The light that maps to 1; > 0. |
| `x` | `float` | Scene light, 1.0 at SDR white; below 0 counts as 0. |

Returns: 0 at 0, 1 at `white`, above 1 beyond it.

## Related

- [Reinhard](reinhard.md)
- [ITone](i-tone.md)
