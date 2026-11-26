# IColorSpace

> A colour space `Color.from`, `Color.to`, `Color.mix` and `convert` are specialised for at compile time.

Source: https://skathi.land/shaders/i-color-space/

- Kind: Interface (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
interface IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();            // 0, 2, or -1 for no hue
    static bool achromatic(float3 c); // the hue is powerless
};
```

## Behavior

- Every space converts through linear sRGB. Generic code over `S : IColorSpace` is specialised by the compiler: there is no dynamic dispatch, and only the spaces used are compiled in.
- A space of your own is a struct that implements the four functions.

## Related

- [convert](convert.md)
- [Color.from](color-from.md)
- [Color.to](color-to.md)
- [Color.mix](color-mix.md)
