# [SkFeature]

> A device feature the shader needs that the build cannot tell from its code, such as `[SkFeature("float32-filterable")]` for a filtering sampler used on an r32float texture. `loadShader` refuses a device created without it. Goes on an entry point, or on the `shade` method of a pass struct.

Source: https://skathi.land/shaders/sk-gpu-skfeature/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

[SkFeature(string name)]
```
