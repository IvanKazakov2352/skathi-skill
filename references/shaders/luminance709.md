# luminance709

> BT.709 luminance of linear light, `dot(rgb, SK_LUMA_709)`: 1.0 at SDR white.

Source: https://skathi.land/shaders/luminance709/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// BT.709 luminance of linear light, 1.0 at SDR white. Any sign.
float luminance709(float3 rgb);
/// BT.709 / sRGB luminance weights.
static const float3 SK_LUMA_709 = float3(0.2126, 0.7152, 0.0722);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `rgb` | `float3` | Linear light, any sign. |

## Behavior

- On sRGB-encoded values it is not luminance; decode with `sk_frame_to_linear` first.

## Related

- [perChannel](tone-per-channel.md)
- [sk_luma](sk-luma.md)
