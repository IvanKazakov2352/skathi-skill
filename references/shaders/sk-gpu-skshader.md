# [SkShader]

> An entry point: `[SkShader("vertex")]`, `[SkShader("fragment")]` or `[SkShader("compute")]` on a function. Its name is the `entryPoint` in JS. Slang's own `[shader]` does the same.

Source: https://skathi.land/shaders/sk-gpu-skshader/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

[SkShader(string stage)]
```
