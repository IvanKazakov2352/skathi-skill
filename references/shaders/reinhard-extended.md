# ReinhardExtended

> Reinhard with a white point, `x (1 + x / white²) / (1 + x)`: `white` maps to exactly 1.

Source: https://skathi.land/shaders/reinhard-extended/

- Kind: Struct (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
ReinhardExtended(float white);
float at(float x);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `white` | `float` | The light that maps to 1; > 0. |
| `x` | `float` | Scene light, 1.0 at SDR white; below 0 counts as 0. |

Returns: 0 at 0, 1 at `white`, above 1 beyond it.

## Related

- [Reinhard](reinhard.md)
- [ITone](i-tone.md)
