# sk_premultiply

> Straight alpha to premultiplied: `float4(c.rgb * c.a, c.a)`.

Source: https://skathi.land/shaders/sk-premultiply/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 sk_premultiply(float4 color);
```

## Related

- [Color.toPremultiplied](color-to-premultiplied.md)
