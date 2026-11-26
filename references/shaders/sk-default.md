# [SkDefault]

> A parameter's default, written as in CSS: `"1.5"`, `"0 0.5"`, `"#7fd4ff"`.

Source: https://skathi.land/shaders/sk-default/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkDefault("1.5")] float speed;
[SkDefault("0 0.5")] float2 origin;
[SkColor] [SkDefault("#ffffff28")] float4 tint;
```

## Behavior

- A string, so one attribute covers every width and a colour can be a hex literal (`#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`).
- One number fills every component of a vector; otherwise the count must match.
- On an `SkTexture` it is the colour the image reads as while it is missing.
