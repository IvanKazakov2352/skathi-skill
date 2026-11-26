# Sdf.box

> An axis-aligned box `halfSize` px from centre to edge.

Source: https://skathi.land/shaders/sdf-box/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.box(float2 p, float2 halfSize);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `halfSize` | `float2` | Half the width and height, pixels. |
