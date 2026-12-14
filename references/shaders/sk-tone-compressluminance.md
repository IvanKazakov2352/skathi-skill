# compressLuminance

> Luminance above `start` compressed smoothly, approaching `2 * start` for very bright light, the colour scaled to match so hue and saturation stay; below `start` the colour passes unchanged. For a glow or bloom that should brighten without blowing out.

Source: https://skathi.land/shaders/sk-tone-compressluminance/

- Kind: Function (sk.tone)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

float3 compressLuminance(float3 rgb, float start);
```
