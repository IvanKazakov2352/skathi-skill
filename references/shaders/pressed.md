# pressed

> Ease from 0 to 1 while held, then back to 0 from the level reached on release.

Source: https://skathi.land/shaders/pressed/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float pressed(float time, float4 press, float3 release, float attack, float decay);
```

## Behavior

- The last two arguments are rise and fall durations in seconds. Zero gives an immediate change.

## Examples

### Usage

```slang
[SkPress] [SkAnimatedFor(0.12)] float4 press;
[SkRelease] [SkAnimatedFor(0.25)] float3 up;

float amount = pressed(input.time, press, up, 0.12, 0.25);
```

## Related

- [[SkPress]](sk-press.md)
- [[SkRelease]](sk-release.md)
- [[SkAnimatedFor]](sk-animated-for.md)
