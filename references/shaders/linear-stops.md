# LinearStops

> CSS `linear()` with `N` stops: straight segments between (input, output) points.

Source: https://skathi.land/shaders/linear-stops/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
LinearStops<let N : int>(float2 points[N]);
float at(float t);

// linear(0, 0.25 75%, 1)
LinearStops<3>({ float2(0.0, 0.0), float2(0.75, 0.25), float2(1.0, 1.0) })
```

## Behavior

- Each stop carries its input: CSS spreads the inputs you leave out evenly, so write them as CSS would have resolved them.
- An input below an earlier one is raised to it, as in CSS; two stops at one input make a jump. Outside the stops the first and last segments extend.
- The stops are looped over at compile time, so keep `N` small.

## Related

- [IEasing](i-easing.md)
