# EffectInput.centered

> `local`, remapped so that (0,0) is the element centre and the SHORTER axis spans -1..1 — the coordinate system almost every procedural pattern actually wants, because it does not stretch with the element.

Source: https://skathi.land/shaders/effect-input-centered/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
float2 centered();
```
