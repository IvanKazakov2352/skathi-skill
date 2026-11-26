# @media (currently-compute-pressure)

> Tests the current CPU pressure state.

Source: https://skathi.land/css/media-currently-compute-pressure/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. Browsers ignore it; Skathi reads it.

## Behavior

- The bare feature always matches. Use discrete keyword queries and `matchMedia` change events.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `nominal` | Supported | 0.7.0 |  |
| `fair` | Supported | 0.7.0 |  |
| `serious` | Supported | 0.7.0 |  |
| `critical` | Supported | 0.7.0 |  |

## Related

- [@media (currently-power-scheme)](media-currently-power-scheme.md)
- [effect-quality](effect-quality.md)
