# fullscreenVertex

> Corner `vertexIndex` (0, 1 or 2) of a triangle that covers the target: (-1, 1), (-1, -3) and (3, 1) in clip space, so the target is the quarter of it where `uv` runs 0..1.

Source: https://skathi.land/shaders/sk-gpu-fullscreen-fullscreenvertex/

- Kind: Function (sk.gpu.fullscreen)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.fullscreen;

FullscreenVarying fullscreenVertex(uint vertexIndex);
```
