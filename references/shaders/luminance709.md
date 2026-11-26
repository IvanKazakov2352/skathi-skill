# luminance709

> BT.709 luminance of linear light, `dot(rgb, SK_LUMA_709)`: 1.0 at SDR white.

Source: https://skathi.land/shaders/luminance709/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
static const float3 SK_LUMA_709 = float3(0.2126, 0.7152, 0.0722);
float luminance709(float3 rgb);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `rgb` | `float3` | Linear light, any sign. |

## Behavior

- On sRGB-encoded values it is not luminance; decode with `sk_frame_to_linear` first.

## Related

- [perChannel](tone-per-channel.md)
- [sk_luma](sk-luma.md)
