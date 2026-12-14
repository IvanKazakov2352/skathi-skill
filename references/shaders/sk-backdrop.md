# [SkBackdrop]

> The effect reads what is behind its element: `input.backdrop` and `backdropAt`.

Source: https://skathi.land/shaders/sk-backdrop/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkBackdrop]
```

## Behavior

- The renderer copies the render target for the effect and draws its quad with blending disabled: the effect owns every pixel of it, and the engine restores the untouched backdrop outside the element's coverage.
- Backdrop samples are premultiplied and sRGB-encoded; `Color.fromPremultiplied` reads them. `[SkBackdropLinear]` hands them over in linear light instead.
- In an HDR window the result may keep the HDR light it read: it is cut at the brightest value under the pixel rather than at SDR white, so glass over HDR video does not dim its highlights. In an SDR window it is cut at SDR white as before.
- Without `[SkBackdropReach]` each frame copies the whole window. Implied by `[SkBackdropRadius]`, `[SkBackdropReach]` and `[SkBackdropLinear]`.

## Examples

### Usage

```slang
[SkBackdrop]
struct MyEffect : IEffect { ... };
```

## Related

- [[SkBackdropReach]](sk-backdrop-reach.md)
- [[SkBackdropRadius]](sk-backdrop-radius.md)
- [[SkBackdropLinear]](sk-backdrop-linear.md)
- [EffectInput.backdropAt](effect-input-backdrop-at.md)
