# [SkPointerTimes]

> A `float3` of effect-clock times: when the pointer last moved, entered and left the window.

Source: https://skathi.land/shaders/sk-pointer-times/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkPointerTimes] [SkAnimatedFor(0.5)] float3 seen;
```

## Behavior

- The pointer is in the window while `y > z`. About -1e4 until each happens. `sk_pointer_presence` turns the three into a fade.

## Related

- [sk_pointer_presence](sk-pointer-presence.md)
