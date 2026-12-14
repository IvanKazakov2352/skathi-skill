# Hable

> A filmic curve with a toe and a shoulder (the Hable form with its usual constants), scaled so `white` maps to 1. 0 maps to 0; above `white` it rises slowly towards about 1.29 (white 11.2).

Source: https://skathi.land/shaders/hable/

- Kind: Struct (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

struct Hable : ITone
{
    float white;
    __init(float white = 11.2);
    float at(float x);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `white` (optional) | `float` | The light that maps to 1; > 0. Default: `11.2`. |
| `x` | `float` | Scene light, 1.0 at SDR white; below 0 counts as 0. |

Returns: 0 at 0, 1 at `white`; beyond it the curve keeps rising slowly, towards about 1.29 for the default white.

## Behavior

- `saturate` the result when the output must stay within 0..1.

## Related

- [AcesFitted](aces-fitted.md)
- [ITone](i-tone.md)
