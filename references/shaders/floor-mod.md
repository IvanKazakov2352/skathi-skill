# floorMod

> `x` wrapped into [0, y) for y > 0 (GLSL `mod`): unlike HLSL `fmod`, a negative `x` wraps upwards, so -0.25 mod 1 is 0.75.

Source: https://skathi.land/shaders/floor-mod/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.math;

/// `x` wrapped into [0, y) for y > 0 (GLSL `mod`): unlike HLSL `fmod`, a negative `x` wraps upwards, so -0.25 mod 1 is 0.75.
float floorMod(float x, float y);
/// Per component `floorMod`.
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
