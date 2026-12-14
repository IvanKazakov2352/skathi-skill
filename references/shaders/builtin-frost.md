# frost()

> blurred backdrop + crystalline grain + rim highlight

Source: https://skathi.land/shaders/builtin-frost/

- Kind: Effect (Built-in effects)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```css
--shading: frost(<number:strength>, <length:radius>?, <color:tint>?);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `strength` | `number` | Clamped to 0…1. |
| `radius` (optional) | `length` | Clamped to 0…25. Default: `12px`. |
| `tint` (optional) | `color` | Optional. Default: `color(srgb 1 1 1 / 0.06)`. |
