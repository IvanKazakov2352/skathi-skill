# ridged

> Ridged noise: `fbm` of (1 - |N|)^2, sharp crests where N crosses 0. Range [0, 1].

Source: https://skathi.land/shaders/ridged/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

float ridged<N : INoise>(float2 p, float octaves = 5.0, float lacunarity = 2.0, float gain = 0.5);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in noise cells: scale `input.px` by one over the feature size. |
| `octaves` (optional) | `float` | Layers summed, up to `MAX_OCTAVES` (8); a fraction fades the last one in. Default: `5.0`. |
| `lacunarity` (optional) | `float` | How much finer each layer is than the last. Default: `2.0`. |
| `gain` (optional) | `float` | How much weaker each layer is than the last. Default: `0.5`. |

Returns: [0, 1], 1 on a crest.

## Behavior

- Cost: as `fbm`.

## Examples

### Veins

```slang
float v = pow(ridged<Simplex>(input.px / 70.0, 4.0), 6.0);
return float4(0.6, 0.9, 1.0, 1.0) * v * input.coverage;
```

## Related

- [fbm](fbm.md)
- [turbulence](turbulence.md)
