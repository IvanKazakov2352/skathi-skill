# turbulence

> `fbm` of the noise's absolute value: billowy, with creases where it crosses zero.

Source: https://skathi.land/shaders/turbulence/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float turbulence<N : INoise>(float2 p, float octaves = 5.0, float lacunarity = 2.0, float gain = 0.5);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in noise cells: scale `input.px` by one over the feature size. |
| `octaves` (optional) | `float` | Layers summed, up to `MAX_OCTAVES` (8); a fraction fades the last one in. Default: `5.0`. |
| `lacunarity` (optional) | `float` | How much finer each layer is than the last. Default: `2.0`. |
| `gain` (optional) | `float` | How much weaker each layer is than the last. Default: `0.5`. |

Returns: [0, 1].

## Behavior

- Cost: as `fbm`.

## Examples

### Fire-like billows

```slang
float v = turbulence<Perlin>(input.px / 60.0, 5.0);
return float4(1.0, 0.45, 0.1, 1.0) * v * input.coverage;
```

## Related

- [fbm](fbm.md)
- [ridged](ridged.md)
