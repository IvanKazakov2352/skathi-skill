# [SkPress]

> The latest press position (`.xy`), time (`.z`) and held flag (`.w`) in four host slots.

Source: https://skathi.land/shaders/sk-press/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkPress]
```

## Behavior

- A primary mouse button, touch or pen contact on the element or any descendant counts as a press. Disabled controls and `pointer-events: none` elements are skipped without blocking other ancestors.
- `.xy` uses `input.local` units, recomputed at paint like `[SkPointer]` after layout or transforms. Moving the pointer leaves the press point alone.
- `.z` is in `input.time` seconds and starts at -10000. Each press repaints immediately. `[SkAnimatedFor]` extends painting from that time.
- The newest contact sets `.xyz`. `.w` stays 1 while any contact that began here is down and is 0 otherwise.

## Examples

### Usage

```slang
[SkPress] [SkAnimatedFor(0.6)] float4 press;
```

## Related

- [[SkRelease]](sk-release.md)
- [[SkPointer]](sk-pointer.md)
- [sincePress](since-press.md)
- [pressed](pressed.md)
