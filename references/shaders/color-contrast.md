# Color.contrast

> The WCAG contrast ratio with another colour: 1 to 21 for SDR colours.

Source: https://skathi.land/shaders/color-contrast/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float contrast(Color other);
```

## Behavior

- WCAG 2 asks for 4.5 for body text and 3 for large text.
- Alpha is ignored: composite a translucent colour over what is behind it first.
- Negative luminance, a colour outside the sRGB gamut, counts as black.

## Examples

### Pick black or white text for a background

```slang
Color bg = Color.fromPremultiplied(input.backdrop);
Color ink = bg.contrast(Color.fromHex(0x000000)) >= bg.contrast(Color.fromHex(0xffffff))
    ? Color.fromHex(0x000000)
    : Color.fromHex(0xffffff);
```

## Related

- [Color.luminance](color-luminance.md)
