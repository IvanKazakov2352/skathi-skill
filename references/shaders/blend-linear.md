# blendLinear

> `blend<M>` on `Color`s in linear light: physically even for screen and multiply, but not what CSS shows.

Source: https://skathi.land/shaders/blend-linear/

- Kind: Function (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color blendLinear<M : IBlendMode>(Color below, Color above);
```

## Behavior

- Light adds in linear space, so a `Blend.Screen` of two lamps or a `Blend.Multiply` filter looks physically right here. Use `blend` to match a browser.

## Related

- [blend](blend.md)
- [Color](color.md)
