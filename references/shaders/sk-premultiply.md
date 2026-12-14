# sk_premultiply

> Straight alpha -> premultiplied.

Source: https://skathi.land/shaders/sk-premultiply/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

float4 sk_premultiply(float4 color);
```

Returns: `float4(c.rgb * c.a, c.a)` for the straight-alpha input `c`.

## Related

- [Color.toPremultiplied](color-to-premultiplied.md)
