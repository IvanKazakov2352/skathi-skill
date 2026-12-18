# [SkDefault]

> The parameter's default, written the way it would be written in CSS: `"1.5"`, `"0 0.5"`, `"#7fd4ff"`, `"#ffffff28"`.

Source: https://skathi.land/shaders/sk-default/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkDefault(string value)]
```

## Behavior

- A string, so one attribute covers every width and a colour can be a hex literal (`#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`).
- One number fills every component of a vector; otherwise the count must match.
- An enum takes a case name or its number, as in `[SkDefault("soft-dots")] Shape shape;`. Without a default, the first declared case is selected.
- On an `SkTexture` it is the colour the image reads as while it is missing.

## Examples

### Usage

```slang
[SkDefault("1.5")] float speed;
[SkDefault("0 0.5")] float2 origin;
[SkColor] [SkDefault("#ffffff28")] float4 tint;
```
