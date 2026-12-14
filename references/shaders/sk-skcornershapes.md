# SkCornerShapes

> `gpui::CornerShapes`, CSS `corner-shape`; see `sk_shaped_corner_piece`.

Source: https://skathi.land/shaders/sk-skcornershapes/

- Kind: Struct (sk)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

struct SkCornerShapes
{
    uint top_left;
    uint top_right;
    uint bottom_right;
    uint bottom_left;
}
```
