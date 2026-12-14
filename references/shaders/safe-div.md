# safeDiv

> `a / b`, or `fallback` where `b` is 0: never an infinity or a NaN from a zero divisor.

Source: https://skathi.land/shaders/safe-div/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.math;

/// `a / b`, or `fallback` where `b` is 0: never an infinity or a NaN from a zero divisor.
float safeDiv(float a, float b, float fallback = 0.0);
/// Per component `safeDiv`.
vector<float, N> safeDiv<let N : int>(vector<float, N> a, vector<float, N> b, float fallback = 0.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `a` | `float` | The dividend. |
| `b` | `float` | The divisor; checked against exactly 0. |
| `fallback` (optional) | `float` | The result where `b` is 0. Default: `0.0`. |

## Behavior

- The vector form checks each component on its own.
