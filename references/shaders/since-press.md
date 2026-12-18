# sincePress

> Seconds since the latest press, clamped to zero if the shader clock lags behind the event.

Source: https://skathi.land/shaders/since-press/

- Kind: Function (sk.ease)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

float sincePress(float time, float4 press);
```

## Behavior

- Pass a `[SkPress]` field. Before the first press the age is at least 10000 seconds.

## Examples

### Usage

```slang
float age = sincePress(input.time, press);
```

## Related

- [[SkPress]](sk-press.md)
- [sinceRelease](since-release.md)
- [pressed](pressed.md)
