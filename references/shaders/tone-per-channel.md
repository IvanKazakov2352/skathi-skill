# perChannel

> A tone curve on each channel, or on BT.709 luminance with the colour scaled to match (`byLuminance`).

Source: https://skathi.land/shaders/tone-per-channel/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float3 perChannel<T : ITone>(T curve, float3 rgb);
float3 byLuminance<T : ITone>(T curve, float3 rgb);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `curve` | `ITone` | The curve. |
| `rgb` | `float3` | Straight linear light. |

## Behavior

- `perChannel` drives bright saturated colours towards white; `byLuminance` keeps hue and saturation, so a channel can end above the curve's range.
- `byLuminance` returns black where luminance is 0 or below.

## Related

- [ITone](i-tone.md)
- [luminance709](luminance709.md)
