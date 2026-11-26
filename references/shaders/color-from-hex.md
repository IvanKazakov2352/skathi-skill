# Color.fromHex

> From a CSS hex colour written as a number: `Color.fromHex(0x7fd4ff)`.

Source: https://skathi.land/shaders/color-from-hex/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
static Color fromHex(uint rrggbb, float alpha = 1.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `rrggbb` | `uint` | Red, green and blue bytes, sRGB-encoded. |
| `alpha` (optional) | `float` | Straight alpha. Default: `1.0`. |
