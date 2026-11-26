# pqEncode

> SMPTE ST 2084 (PQ): absolute nits 0..10000 to a signal 0..1, and back with `pqDecode`.

Source: https://skathi.land/shaders/pq-encode/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
vector<float, N> pqEncode(vector<float, N> nits);
vector<float, N> pqDecode(vector<float, N> signal);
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
