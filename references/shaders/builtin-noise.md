# noise()

> film grain over the element

Source: https://skathi.land/shaders/builtin-noise/

- Kind: Effect (Built-in effects)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```css
--shading: noise(<number:amount>, <length:scale>?, <number:speed>?);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | `number` | Clamped to 0…1. |
| `scale` (optional) | `length` | Clamped to 0.05…64. Default: `1.5px`. |
| `speed` (optional) | `number` | Clamped to 0…120. Default: `0`. |
