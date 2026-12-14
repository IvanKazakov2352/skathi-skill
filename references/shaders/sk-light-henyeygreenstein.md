# henyeyGreenstein

> The Henyey-Greenstein phase function of scattering in a medium (fog, haze, light shafts): the share of light turned by an angle whose cosine is `cosTheta`, per steradian, from `g` in (-1, 1), 0 scattering evenly, towards 1 forwards, towards -1 back. It integrates to 1 over the sphere. Finite and positive for every `g` in (-1, 1) and `cosTheta` in [-1, 1]; ±1 for `g` is taken as the nearest float inside.

Source: https://skathi.land/shaders/sk-light-henyeygreenstein/

- Kind: Function (sk.light)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

float henyeyGreenstein(float cosTheta, float g);
```
