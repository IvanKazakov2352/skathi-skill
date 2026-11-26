# Reinhard

> `x / (1 + x)`: all of 0..∞ into 0..1, never reaching 1.

Source: https://skathi.land/shaders/reinhard/

- Kind: Struct (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Reinhard();
float at(float x);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float` | Scene light, 1.0 at SDR white; below 0 counts as 0. |

Returns: 0..1, 0.5 at SDR white.

## Related

- [ReinhardExtended](reinhard-extended.md)
- [ITone](i-tone.md)
