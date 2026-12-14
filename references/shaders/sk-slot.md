# [SkSlot]

> Pins this parameter to an explicit slot in the 32-float parameter block, instead of letting the packer choose. Unpinned fields then fill the gaps in declaration order.

Source: https://skathi.land/shaders/sk-slot/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkSlot(int index)]
```

## Behavior

- Only for a packing that is already a published contract: CSS transitions interpolate slot by slot. A new effect never needs it.
- The slot must be free, inside 0..31, and a vector must not straddle a four-slot boundary.

## Examples

### Usage

```slang
[SkSlot(4)] float value;
```
