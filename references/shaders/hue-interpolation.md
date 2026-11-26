# HueInterpolation

> How `mix` goes round the hue circle in a polar space, as CSS `shorter | longer | increasing | decreasing hue`.

Source: https://skathi.land/shaders/hue-interpolation/

- Kind: Enum (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
enum HueInterpolation { Shorter, Longer, Increasing, Decreasing }
```

## Behavior

- Half turns stay as CSS leaves them: `Shorter` from 0° to 180° goes up, from 180° to 0° goes down.

## Related

- [Color.mix](color-mix.md)
