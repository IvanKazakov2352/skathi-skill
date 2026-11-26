# warp

> Domain warping: the point moved by two `fbm`s of a noise, for marbled, smoky patterns. Feed the result to any noise.

Source: https://skathi.land/shaders/warp/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 warp<N : INoise>(float2 p, float strength, float octaves = 4.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in noise cells. |
| `strength` | `float` | How far the point moves, in cells, at the extremes of the `fbm`s. |
| `octaves` (optional) | `float` | Octaves of each `fbm`. Default: `4.0`. |

Returns: The moved point: `p` plus up to `strength` on each axis.

## Behavior

- Cost: two `fbm`s; the noise you read at the result comes on top.

## Examples

### Marble

```slang
float2 q = warp<Simplex>(input.px / 100.0, 1.5);
float v = fbm<Simplex>(q, 4.0) * 0.5 + 0.5;
return float4(v, v * 0.95, v * 0.9, 1.0) * input.coverage;
```

## Related

- [fbm](fbm.md)
- [curl](curl.md)
