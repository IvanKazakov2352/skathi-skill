# sk_hash12

> Deterministic hashes of a 2D point: one or two values in 0..1, no texture needed.

Source: https://skathi.land/shaders/sk-hash/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

/// Deterministic hash of a 2D point -> 0..1. Cheap, no texture needed.
float sk_hash12(float2 p);
/// Deterministic hash of a 2D point -> two independent 0..1 values.
float2 sk_hash22(float2 p);
```
