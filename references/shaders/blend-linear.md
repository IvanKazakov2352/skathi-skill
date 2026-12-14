# blendLinear

> `blend<M>` on `Color`s in linear light: physically additive modes (screen, multiply) look right there, but the result differs from CSS.

Source: https://skathi.land/shaders/blend-linear/

- Kind: Function (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

Color blendLinear<M : IBlendMode>(Color below, Color above);
```

## Behavior

- Light adds in linear space, so a `Blend.Screen` of two lamps or a `Blend.Multiply` filter looks physically right here. Use `blend` to match a browser.

## Related

- [blend](blend.md)
- [Color](color.md)
