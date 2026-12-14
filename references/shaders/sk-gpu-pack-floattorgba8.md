# floatToRgba8

> The 32 bits of `v` as the four channels of an `rgba8unorm` texel, its low byte in red. Written to the texel unblended and read back unfiltered, `rgba8ToFloat` gives the same bits for 0, ±∞ and normal `v`; GPUs may flush a subnormal to 0 and turn a NaN into another NaN.

Source: https://skathi.land/shaders/sk-gpu-pack-floattorgba8/

- Kind: Function (sk.gpu.pack)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.pack;

float4 floatToRgba8(float v);
```
