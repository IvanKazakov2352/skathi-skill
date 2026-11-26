# [SkHistory]

> The effect keeps state per element from frame to frame: two RGBA 16-bit float textures the size of its quad.

Source: https://skathi.land/shaders/sk-history/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkHistory]
struct MyEffect : IEffect { ... };
```

## Behavior

- Each step stores what `update` returns for every texel, unclamped; without an `update` it stores what `shade` returned.
- A history steps at most once per painted frame and about 75 times a second, and only while the window repaints: keep the effect animated for as long as the state should change.
- No history on a quad longer than 4096 device pixels on a side, and at most 256 MiB of histories per window; past them it reads zeros.

## Related

- [EffectInput.historyAt](effect-input-history-at.md)
- [IEffect](i-effect.md)
