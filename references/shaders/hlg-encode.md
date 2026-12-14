# hlgEncode

> BT.2100 HLG OETF: normalised scene light 0..1 to a signal 0..1, and back with `hlgDecode`.

Source: https://skathi.land/shaders/hlg-encode/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// BT.2100 HLG OETF: signal 0..1 from normalised scene light 0..1 (clamped to that range).
float hlgEncode(float e);
/// Per component `hlgEncode`.
vector<float, N> hlgEncode<let N : int>(vector<float, N> e);
/// BT.2100 HLG inverse OETF: normalised scene light 0..1 from a signal 0..1 (clamped).
float hlgDecode(float signal);
/// Per component `hlgDecode`.
vector<float, N> hlgDecode<let N : int>(vector<float, N> signal);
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
