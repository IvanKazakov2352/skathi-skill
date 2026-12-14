# packRgba8

> RGBA in 0..1 as one `uint`, 8 bits a channel rounded to the nearest step, red in the low byte: the layout of WGSL's `pack4x8unorm`, for a colour in a storage buffer.

Source: https://skathi.land/shaders/sk-gpu-pack-packrgba8/

- Kind: Function (sk.gpu.pack)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.pack;

uint packRgba8(float4 c);
```
