# Color.toPremultiplied

> Premultiplied, sRGB-encoded RGBA: what `shade` returns by default.

Source: https://skathi.land/shaders/color-to-premultiplied/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 toPremultiplied();
```

## Behavior

- Values above SDR white stay in the result; the engine's clamp after `shade` limits them, not this.

## Related

- [Color.fromPremultiplied](color-from-premultiplied.md)
- [IEffect](i-effect.md)
