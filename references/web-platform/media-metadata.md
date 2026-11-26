# MediaMetadata

> The title, artist, album and artwork of the media being played.

Source: https://skathi.land/web-platform/media-metadata/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/API/MediaMetadata

## Behavior

- System media controls and media keys (Windows: the media flyout; macOS: Now Playing).

## Examples

### Describe a podcast episode

```ts
function showEpisode(episode: Episode) {
  navigator.mediaSession.metadata = new MediaMetadata({
    title: episode.title,
    artist: episode.show,
    artwork: [
      { src: episode.smallArt, sizes: "96x96" },
      { src: episode.largeArt, sizes: "512x512", type: "image/png" },
    ],
  });
}
```

## Edge cases

- A field you leave out reads as `""`.
- `artwork` returns the same frozen array until you assign a new one.
- An artwork entry without `src` throws a `TypeError`.

## Related

- [navigator.mediaSession](navigator-media-session.md)
