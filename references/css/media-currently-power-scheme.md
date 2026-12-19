# @media (currently-power-scheme)

> Tests the active system power profile.

Source: https://skathi.land/css/media-currently-power-scheme/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- The bare feature always matches. Systems without an explicit profile report `balanced`. A power source change alone does not select a profile.
- An awake hold leaves the selected profile alone. Use [`power.keepAwake()`](../std/power.md) to prevent idle sleep while a task runs.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `balanced` | Supported | 0.7.0 |  |
| `saving` | Supported | 0.7.0 |  |
| `performance` | Supported | 0.7.0 |  |

## Related

- [@media (currently-compute-pressure)](media-currently-compute-pressure.md)
- [effect-quality](effect-quality.md)
