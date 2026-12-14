# haptic-target

> Routes feedback to auto, mouse or pen.

Source: https://skathi.land/css/haptic-target/

- Kind: Property (Interaction)
- Status in Skathi: Supported since 0.6.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- auto follows the interaction. For keyboard activation the platform selects the current device. mouse includes touchpads.
- Defaults to the interaction device. Mouse includes touchpads.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.6.0 |  |
| `pen` | Supported | 0.6.0 |  |
| `mouse` | Supported | 0.6.0 |  |
