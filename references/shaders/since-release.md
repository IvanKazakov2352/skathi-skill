# sinceRelease

> Seconds since the latest release or cancellation, clamped to zero.

Source: https://skathi.land/shaders/since-release/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float sinceRelease(float time, float3 release);
```

## Behavior

- Pass a `[SkRelease]` field. Before the first release the age is at least 10000 seconds.

## Examples

### Usage

```slang
float age = sinceRelease(input.time, up);
```

## Related

- [[SkRelease]](sk-release.md)
- [sincePress](since-press.md)
- [pressed](pressed.md)
