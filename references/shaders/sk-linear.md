# [SkLinear]

> On an `SkTexture`: the image is data, sampled as its file stores it, without premultiplying.

Source: https://skathi.land/shaders/sk-linear/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkLinear]
```

## Behavior

- For normal maps, noise and lookup tables. Alpha is just a fourth channel.
- Without it an image is colour, sampled premultiplied in the same sRGB-encoded space as the backdrop.

## Examples

### Usage

```slang
[SkLinear] SkTexture normals;
```

## Related

- [SkTexture](sk-texture.md)
