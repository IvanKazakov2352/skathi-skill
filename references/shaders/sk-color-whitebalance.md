# whiteBalance

> A white-balance grade on linear light: `temperature` -1..1 multiplies towards cool blue or warm orange (1.2, 1, 0.8 at +1), `tint` -1..1 multiplies towards magenta or green (0.95, 1.1, 0.95 at +1), so black stays black. Negative results become 0; nothing is clamped above.

Source: https://skathi.land/shaders/sk-color-whitebalance/

- Kind: Function (sk.color)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 whiteBalance(float3 rgb, float temperature, float tint);
```
