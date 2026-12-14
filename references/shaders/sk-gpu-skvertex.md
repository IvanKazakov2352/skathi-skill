# [SkVertex]

> A vertex buffer: its fields are packed one after another, and `structs.<Name>.vertexLayout()` in JS gives the layout with the shader locations of the entry point that takes it.

Source: https://skathi.land/shaders/sk-gpu-skvertex/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

[SkVertex]
```
