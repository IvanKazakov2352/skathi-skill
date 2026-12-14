# PassInput

> The pixel an `IFullscreenPass` shades.

Source: https://skathi.land/shaders/sk-gpu-passinput/

- Kind: Struct (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

struct PassInput
{
    /// 0..1 across the target, (0, 0) at its top-left corner, as texture coordinates run.
    float2 uv;
    /// The pixel's centre in the target's pixels: (0.5, 0.5) for the top-left one.
    float2 px;
}
```
