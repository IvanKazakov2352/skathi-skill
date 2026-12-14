# wavelengthToSrgb

> The sRGB-encoded colour of light of one wavelength in nanometres (Dan Bruton's piecewise fit): violet at 380, blue at 440, cyan at 490, green at 510, yellow at 580, red from 645, fading towards both ends of 380..780 and black outside it.

Source: https://skathi.land/shaders/sk-color-wavelengthtosrgb/

- Kind: Function (sk.color)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 wavelengthToSrgb(float nm);
```
