# TextureSource

> A texture through a sampler, in the texture's pixels: (0, 0) at its top-left corner, texel centres at k + 0.5. Reads level 0 with `SampleLevel`, so any stage can use it; bilinear filtering needs a sampler with `magFilter` and `minFilter` set to `"linear"`.

Source: https://skathi.land/shaders/sk-gpu-sample-texturesource/

- Kind: Struct (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

struct TextureSource : ISampler
{
    /// The texture's size in pixels.
    float2 size;
    __init(Texture2D<float4> texture, SamplerState sampler);
    float4 at(float2 px);
    float2 texelOffset();
}
```
