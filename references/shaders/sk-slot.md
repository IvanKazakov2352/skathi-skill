# [SkSlot]

> Pins a parameter to a slot of the 32-float block instead of letting the packer choose.

Source: https://skathi.land/shaders/sk-slot/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
[SkSlot(4)] float value;
```

## Behavior

- Only for a packing that is already a published contract: CSS transitions interpolate slot by slot. A new effect never needs it.
- The slot must be free, inside 0..31, and a vector must not straddle a four-slot boundary.
