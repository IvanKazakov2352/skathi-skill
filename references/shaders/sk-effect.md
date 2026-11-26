# [SkEffect]

> Names the effect: `[SkEffect("ripple")]` is `--shading: ripple(...)` in CSS.

Source: https://skathi.land/shaders/sk-effect/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkEffect("ripple")]
struct Ripple : IEffect
{
    float4 shade(EffectInput input) { ... }
};
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | A lowercase CSS ident, `[a-z][a-z0-9-]*`. |

## Behavior

- Required, exactly once, on the one struct in a file that conforms to `IEffect`. A file without it is a module other effects can import.
- The struct's field order is the CSS argument order and the packing order of the 32-float parameter block.
- An app effect cannot take the name of a built-in (`frost`, `noise`, `glow`) or of another app effect.

## Examples

### The smallest effect

```slang
import sk;

[SkEffect("tint")]
struct Tint : IEffect
{
    [SkColor] [SkDefault("#7fd4ff")] float4 color;

    float4 shade(EffectInput input)
    {
        return sk_premultiply(color);
    }
};
```

## Related

- [IEffect](i-effect.md)
- [[SkDoc]](sk-doc.md)
