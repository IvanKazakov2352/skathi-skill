# floorMod

> `x` wrapped into [0, y) for a positive `y`, as GLSL `mod`: a negative `x` wraps upwards.

Source: https://skathi.land/shaders/floor-mod/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float floorMod(float x, float y);
vector<float, N> floorMod<let N : int>(vector<float, N> x, vector<float, N> y);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float` | The value to wrap. |
| `y` | `float` | The period, greater than 0. |

Returns: `x - y * floor(x / y)`: −0.25 wraps to 0.75 for `y` 1.

## Behavior

- HLSL's `fmod` truncates towards zero, so `fmod(-0.25, 1.0)` is −0.25. Angles, tiles and loops want this one.
- Precision follows the size of `x`: at `x` around 1000 a float carries about 6e-5, so wrap a time before it grows if you need finer steps.

## Related

- [safeDiv](safe-div.md)
- [loop](loop.md)
