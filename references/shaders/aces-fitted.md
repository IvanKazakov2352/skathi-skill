# AcesFitted

> A rational fit of the ACES film look (RRT and sRGB ODT) from scene light to SDR display light.

Source: https://skathi.land/shaders/aces-fitted/

- Kind: Struct (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
AcesFitted();
float at(float x);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float` | Scene light, 1.0 at SDR white; below 0 counts as 0. |

Returns: 0..1; 1 is reached near x = 10.

## Behavior

- The fit expects light already scaled by 0.6 relative to ACES' own scale; `exposure(x, -0.737)` first matches it.
- Per channel it desaturates bright colours towards white, as film does; `byLuminance` keeps their hue.

## Related

- [Hable](hable.md)
- [ITone](i-tone.md)
