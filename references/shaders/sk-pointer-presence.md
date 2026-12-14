# sk_pointer_presence

> 0..1: how present the pointer is in the window, from `[SkPointerTimes]` and `input.time`, fading in over `seconds` after it enters and out over `seconds` after it leaves. Pair the field with `[SkAnimatedFor(seconds)]`.

Source: https://skathi.land/shaders/sk-pointer-presence/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

float sk_pointer_presence(float3 times, float time, float seconds);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `times` | `float3` | An `[SkPointerTimes]` field. |
| `time` | `float` | `input.time`. |
| `seconds` | `float` | The fade; pair the field with `[SkAnimatedFor(seconds)]`. |

## Related

- [[SkPointerTimes]](sk-pointer-times.md)
