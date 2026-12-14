# exposure

> Light scaled by `2^stops`: +1 doubles it, -1 halves it. Any sign, any stops.

Source: https://skathi.land/shaders/exposure/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// Light scaled by `2^stops`: +1 doubles it, -1 halves it. Any sign, any stops.
float exposure(float x, float stops);
/// Per component `exposure`.
vector<float, N> exposure<let N : int>(vector<float, N> x, float stops);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float or vector` | Linear light, any sign. |
| `stops` | `float` | Any value. |

## Related

- [softClip](tone-soft-clip.md)
