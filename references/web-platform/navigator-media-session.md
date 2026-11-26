# navigator.mediaSession

> Shows what the app is playing in the system's media controls.

Source: https://skathi.land/web-platform/navigator-media-session/

- Kind: Property (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/mediaSession

## Behavior

- System media controls and media keys (Windows: the media flyout; macOS: Now Playing).

## Examples

### Show the current track in the system media controls

```ts
const session = navigator.mediaSession;
session.metadata = new MediaMetadata({
  title: track.title,
  artist: track.artist,
  album: track.album,
  artwork: [{ src: track.coverUrl, sizes: "512x512", type: "image/png" }],
});
session.playbackState = "playing";
session.setActionHandler("play", () => player.play());
session.setActionHandler("pause", () => player.pause());
session.setActionHandler("nexttrack", () => player.next());
session.setActionHandler("seekto", (d) => player.seek(d.seekTime!));
session.setPositionState({ duration: track.duration, position: player.currentTime });
```

## Edge cases

- Only actions with a handler show as buttons. `setActionHandler(action, null)` removes one.
- Changes made in one task reach the system as one update.
- An unknown action, a position past the duration, or a plain object assigned to `metadata` throws a `TypeError`. An unknown `playbackState` is ignored.
- `setPositionState()` with no fields clears the position.
- The system shows the largest artwork by `sizes`. On Windows the system loads an http(s) artwork URL itself; on macOS the app fetches the image and sends the bytes.

## Related

- [MediaMetadata](media-metadata.md)
