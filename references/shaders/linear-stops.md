# LinearStops

> CSS `linear()` with `N` stops: straight segments between (input, output) points.

Source: https://skathi.land/shaders/linear-stops/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

struct LinearStops<let N : int> : IEasing
{
    float2 points[N];
    __init(float2 points[N]);
    float at(float t);
}
```

## Behavior

- Each stop carries its input: CSS spreads the inputs you leave out evenly, so write them as CSS would have resolved them.
- An input below an earlier one is raised to it, as in CSS; two stops at one input make a jump. Outside the stops the first and last segments extend.
- The stops are looped over at compile time, so keep `N` small.

## Examples

### Match CSS linear(0, 0.25 75%, 1)

```slang
LinearStops<3> curve = LinearStops<3>({ float2(0.0, 0.0), float2(0.75, 0.25), float2(1.0, 1.0) });
float eased = curve.at(t);
```

## Related

- [IEasing](i-easing.md)
