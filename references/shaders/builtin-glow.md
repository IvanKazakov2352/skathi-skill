# glow()

> soft halo centred on the element's rounded edge

Source: https://skathi.land/shaders/builtin-glow/

- Kind: Effect (Built-in effects)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```css
--shading: glow(<color>?, <length:radius>, <number:strength>);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `color` (optional) | `color` | Optional. Default: `color(srgb 1 1 1 / 1)`. |
| `radius` | `length` | Clamped to 0…256. |
| `strength` | `number` | Clamped to 0…1. |
