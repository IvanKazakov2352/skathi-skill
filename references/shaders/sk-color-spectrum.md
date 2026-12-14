# spectrum

> A rainbow for spectral effects, `t` 0..1 (clamped) from violet through blue, green and yellow to red, crossfading linearly between neighbours, so the mixes dim (0, 0.5, 0.5 at 0.375): weights for samples spread across a spectrum, as in a dispersion of several taps. sRGB-encoded.

Source: https://skathi.land/shaders/sk-color-spectrum/

- Kind: Function (sk.color)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 spectrum(float t);
```
