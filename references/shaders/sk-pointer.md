# [SkPointer]

> A `float2` the host fills with the pointer's position in `input.local` units; not a CSS argument.

Source: https://skathi.land/shaders/sk-pointer/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkPointer] float2 pointer;
```

## Behavior

- 0..1 across the element, beyond that outside it, anywhere in the window. The last position stays when the pointer leaves.
- The element repaints when the pointer moves, and only elements whose effect has a pointer parameter do.

## Related

- [[SkPointerTimes]](sk-pointer-times.md)
- [sk_pointer_presence](sk-pointer-presence.md)
