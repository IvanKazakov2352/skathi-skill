# Color.toPremultiplied

> Premultiplied sRGB-encoded RGBA: return it from `shade`.

Source: https://skathi.land/shaders/color-to-premultiplied/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
float4 toPremultiplied();
```

## Behavior

- Values above SDR white stay in the result; the engine's clamp after `shade` limits them, not this.

## Related

- [Color.fromPremultiplied](color-from-premultiplied.md)
- [IEffect](i-effect.md)
