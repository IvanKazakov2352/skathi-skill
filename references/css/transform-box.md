# transform-box

> Sets the reference box for percentage translations and `transform-origin`.

Source: https://skathi.land/css/transform-box/

- Kind: Property (Transforms)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transform-box

## Behavior

- For CSS layout boxes, `fill-box` uses the content box. `stroke-box` and `view-box` use the border box.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `border-box` | Supported | 0.2.0 |  |
| `content-box` | Supported | 0.2.0 |  |
| `fill-box` | Supported | 0.2.0 |  |
| `stroke-box` | Supported | 0.2.0 |  |
| `view-box` | Supported | 0.2.0 |  |

## Edge cases

- For a padded card, `content-box` measures percentage translations from the area inside the padding.

## Related

- [transform-origin](transform-origin.md)
