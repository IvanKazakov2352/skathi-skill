# FullscreenVarying

> What the fullscreen vertex stage hands its fragment stage.

Source: https://skathi.land/shaders/sk-gpu-fullscreen-fullscreenvarying/

- Kind: Struct (sk.gpu.fullscreen)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.fullscreen;

struct FullscreenVarying
{
    float4 position : SV_Position;
    /// 0..1 across the target, (0, 0) at its top-left corner, as texture coordinates run.
    float2 uv;
}
```
