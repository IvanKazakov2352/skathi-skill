# hlgEncode

> BT.2100 HLG OETF: normalised scene light 0..1 to a signal 0..1, and back with `hlgDecode`.

Source: https://skathi.land/shaders/hlg-encode/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float hlgEncode(float e);
float hlgDecode(float signal);              // and vector<float, N> forms
```

| Parameter | Type | Description |
| --- | --- | --- |
| `e` | `float` | Scene light normalised to 0..1; clamped to that range. |
| `signal` | `float` | 0..1; clamped to that range. |

Returns: 0..1; 1/12 maps to 0.5.

## Behavior

- The OETF only: the display-referred OOTF (system gamma) is not applied.

## Related

- [pqEncode](pq-encode.md)
