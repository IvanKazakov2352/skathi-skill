# EffectInput.aa

> Antialiased 0..1 coverage from a signed distance in device pixels. One device pixel of feather, which is what the rest of gpui uses.

Source: https://skathi.land/shaders/effect-input-aa/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
float aa(float distance);
```
