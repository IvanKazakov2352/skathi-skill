# EffectInput.param

> Parameter slot `slot` (0..31) — the raw packing behind the named fields on your effect struct. Bypasses the schema; prefer the fields.

Source: https://skathi.land/shaders/effect-input-param/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
float param(uint slot);
```
