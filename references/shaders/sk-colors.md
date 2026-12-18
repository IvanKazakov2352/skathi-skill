# SkColors

> One CSS argument supplies a list of straight-alpha sRGB colours.

Source: https://skathi.land/shaders/sk-colors/

- Kind: Struct (sk)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

struct SkColors<let N : int>
{
    float4 stops[N];
    int count;
}
```

## Behavior

- Choose a capacity `N` from 1 to 16. The sum of the capacities in one effect can be at most 32 (`EFFECT_COLOR_SLOTS`). Each list uses one of the 32 float slots for its count. The stops live in a separate buffer.
- Read the first `palette.count` entries of `palette.stops` as `float4` values in the same encoding as `[SkColor]`. CSS supplies one to `N` colours separated by spaces. A variable can supply several stops.
- Use space-separated hex colours in `[SkDefault]`. An omitted optional list defaults to one transparent black stop unless you specify another default.
- When the counts match, transitions and animations interpolate each channel of each stop. A change in count switches that list halfway through the animation segment.

## Examples

### Usage

```slang
[SkOptional] [SkDefault("#15204a #ffcd74")] SkColors<12> palette;
```

### Sample a horizontal gradient

Apply it with `--shading: gradient(#15204a #b24b94 #ffcd74)`. The middle stop sits halfway across the box.

```slang
import sk;
import sk.color;

[SkEffect("gradient")]
struct Gradient : IEffect {
    SkColors<12> palette;

    float4 shade(EffectInput input) {
        ColorRamp<12> ramp = ColorRamp<12>.fromSrgb(palette.stops, palette.count);
        return ramp.at(input.local.x).toPremultiplied();
    }
};
```

## Related

- [[SkColor]](sk-color.md)
- [ColorRamp](color-ramp.md)
- [[SkDefault]](sk-default.md)
