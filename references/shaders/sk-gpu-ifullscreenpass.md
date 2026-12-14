# IFullscreenPass

> A pass over every pixel of its target. The build writes its vertex stage (`fullscreenVertex` of `sk.gpu.fullscreen`) and a fragment stage that returns `shade`; `loadShader` gives them as `shader.vertex` and `shader.fragment`. Draw it with `draw(3)` and no vertex buffers.

Source: https://skathi.land/shaders/sk-gpu-ifullscreenpass/

- Kind: Interface (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

interface IFullscreenPass
{
    /// The colour of the pixel, written to the first colour target.
    float4 shade(PassInput input);
}
```
