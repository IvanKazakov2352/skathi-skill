# @media (prefers-reduced-transparency)

> Tests whether the user asked for less transparency.

Source: https://skathi.land/css/media-prefers-reduced-transparency/

- Kind: Media feature (Media features)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency

## Behavior

- On Windows, `reduce` matches while Settings > Personalization > Colors > Transparency effects is off, and updates as soon as it changes.

## Examples

### Opaque panels when transparency is turned off

```css
.flyout {
  background-color: rgb(32 32 32 / 0.7);
  backdrop-filter: blur(20px);
}

@media (prefers-reduced-transparency: reduce) {
  .flyout {
    background-color: rgb(32 32 32);
    backdrop-filter: none;
  }
}
```

## Edge cases

- `(prefers-reduced-transparency)` alone matches what `reduce` matches.

## Limitations

- macOS and Linux always answer `no-preference`.

## Related

- [@media (prefers-reduced-motion)](media-prefers-reduced-motion.md)
- [@media (prefers-color-scheme)](media-prefers-color-scheme.md)
