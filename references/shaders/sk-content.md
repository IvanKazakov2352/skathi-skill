# [SkContent]

> The effect shades its element's own painting, which it reads through `input.content` and `contentAt`.

Source: https://skathi.land/shaders/sk-content/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkContent]
struct MyEffect : IEffect { ... };
```

## Behavior

- The element and its subtree paint into an offscreen group the size of the window, at full opacity, and the effect is drawn in their place.
- The drawn quad is the border box dilated by a `[SkBleed]` parameter. `opacity` applies once, to the result.
- A rotation or skew cannot be drawn by an effect; the element then shows unshaded. Hit testing is unchanged.
- The group is a Backdrop Root: a backdrop effect inside it sees the element's painting, not the page.
- Content samples are premultiplied and sRGB-encoded, like the backdrop.

## Related

- [EffectInput.contentAt](effect-input-content-at.md)
- [[SkBleed]](sk-bleed.md)
