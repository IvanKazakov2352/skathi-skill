# Sdf.box

> An axis-aligned box `halfSize` px from centre to edge.

Source: https://skathi.land/shaders/sdf-box/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float box(float2 p, float2 halfSize);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `halfSize` | `float2` | Half the width and height, pixels. |
