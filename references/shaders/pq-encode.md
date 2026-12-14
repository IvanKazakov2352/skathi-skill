# pqEncode

> SMPTE ST 2084 (PQ): absolute nits 0..10000 to a signal 0..1, and back with `pqDecode`.

Source: https://skathi.land/shaders/pq-encode/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// SMPTE ST 2084 (PQ) signal 0..1 from absolute nits 0..10000 (clamped to that range).
vector<float, N> pqEncode<let N : int>(vector<float, N> nits);
/// Absolute nits 0..10000 from a PQ signal 0..1 (clamped to that range).
vector<float, N> pqDecode<let N : int>(vector<float, N> signal);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `nits` | `vector` | 0..10000; clamped to that range. |
| `signal` | `vector` | 0..1; clamped to that range. |

Returns: `pqEncode`: 0..1 (100 nits is 0.508, 1000 nits 0.752). `pqDecode`: 0..10000 nits.

## Behavior

- For a scalar, pass a `float2` and read `.x`.

## Related

- [sceneToNits](scene-to-nits.md)
- [hlgEncode](hlg-encode.md)
