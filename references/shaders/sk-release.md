# [SkRelease]

> The latest release position (`.xy`) and time (`.z`) in three host slots.

Source: https://skathi.land/shaders/sk-release/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkRelease]
```

## Behavior

- Each element that received the press gets the release at the actual up position, including outside its box with or without capture. Like `[SkPointer]`, coordinates can fall outside 0..1 and follow the current layout and transform.
- `pointercancel`, lost capture and window focus loss end the contact at its last known position. Each ending updates this field, even if another contact is still held.
- `.z` starts at -10000 and uses `input.time` seconds. Mark both press and release with `[SkAnimatedFor]` to repaint after each. Omit unused fields to save their slots.

## Examples

### Usage

```slang
[SkRelease] [SkAnimatedFor(0.3)] float3 up;
```

## Related

- [[SkPress]](sk-press.md)
- [[SkAnimatedFor]](sk-animated-for.md)
- [sinceRelease](since-release.md)
- [pressed](pressed.md)
