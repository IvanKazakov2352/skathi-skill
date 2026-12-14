# [SkPointer]

> A `float2` the host fills with the pointer's position in `input.local` units; not a CSS argument.

Source: https://skathi.land/shaders/sk-pointer/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkPointer]
```

## Behavior

- 0..1 across the element, beyond that outside it, anywhere in the window. The last position stays when the pointer leaves.
- The element repaints when the pointer moves, and only elements whose effect has a pointer parameter do.

## Examples

### Usage

```slang
[SkPointer] float2 pointer;
```

## Related

- [[SkPointerTimes]](sk-pointer-times.md)
- [sk_pointer_presence](sk-pointer-presence.md)
