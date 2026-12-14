# perChannel

> A tone curve on each channel, or on BT.709 luminance with the colour scaled to match (`byLuminance`).

Source: https://skathi.land/shaders/tone-per-channel/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// The curve on each channel. Hue shifts and saturation drops towards white in highlights.
float3 perChannel<T : ITone>(T curve, float3 rgb);
/// The curve on BT.709 luminance, the colour scaled to match: hue and saturation kept, so a channel can end above the curve's range. Zero or negative luminance gives black.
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
