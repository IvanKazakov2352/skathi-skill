# exposure

> Light scaled by `2^stops`: +1 doubles it, −1 halves it.

Source: https://skathi.land/shaders/exposure/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float exposure(float x, float stops);
vector<float, N> exposure(vector<float, N> x, float stops);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float or vector` | Linear light, any sign. |
| `stops` | `float` | Any value. |

## Related

- [softClip](tone-soft-clip.md)
