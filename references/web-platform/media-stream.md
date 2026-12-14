# MediaStream

> A stream of audio or video tracks.

Source: https://skathi.land/web-platform/media-stream/

- Kind: Interface (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/MediaStream
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/mediastream/surface.rs)

## Syntax

```ts
interface MediaStream extends EventTarget {
    getAudioTracks(): MediaStreamTrack[];
    getTracks(): MediaStreamTrack[];
}
```

## Additional instance members

| Kind | Members |
| --- | --- |
| Methods | `getVideoTracks`, `getTrackById`, `addTrack`, `removeTrack`, `clone` |
| Read-only properties | `id`, `active` |
| Writable properties | `onaddtrack`, `onremovetrack` |

## Behavior

- Microphone, behind the app's permission prompt.

## Examples

### Stop the microphone when a call ends

```ts
function hangUp(stream: MediaStream) {
  for (const track of stream.getTracks()) {
    track.stop();
  }
}
```

### Tell the user when the microphone is unplugged

```ts
const [track] = stream.getAudioTracks();
console.info("Using", track.label);
track.addEventListener("ended", () => {
  showBanner("Microphone disconnected");
});
```

## Edge cases

- A track fires `ended` when its device goes away.
- `applyConstraints()` records the constraints and changes nothing.
- `getSettings()` reports `echoCancellation`, `noiseSuppression` and `autoGainControl` as `false` unless the host installed capture processing.
- Setting a `<video>`'s `srcObject` to an audio-only stream throws a `TypeError`; an `<audio>` holds it and plays nothing.

## Limitations

- No camera yet.

## Types

### MediaTrackSettings

```ts
interface MediaTrackSettings {
    readonly echoCancellation?: boolean;
    readonly noiseSuppression?: boolean;
    readonly autoGainControl?: boolean;
    readonly channelCount?: number;
}
```

## Related

- [getUserMedia](get-user-media.md)
- [MediaDevices](media-devices.md)
