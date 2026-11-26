# @media (dynamic-range)

> Tests whether the output device supports high dynamic range.

Source: https://skathi.land/css/media-dynamic-range/

- Kind: Media feature (Media features)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/dynamic-range

## Behavior

- `high` matches while the window's display is in HDR (Windows' HDR mode, a Mac screen with EDR headroom); `standard` always matches. It follows the window to another display.

## Limitations

- Linux always answers `standard`.

## Related

- [@media (video-dynamic-range)](media-video-dynamic-range.md)
- [dynamic-range-limit](dynamic-range-limit.md)
