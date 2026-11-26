# getUserMedia

> Asks for access to a camera or microphone and returns a media stream.

Source: https://skathi.land/web-platform/get-user-media/

- Kind: Method (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia

## Behavior

- Microphone, behind the app's permission prompt.

## Examples

### Open the microphone the user picked

With `exact`, a missing device rejects instead of falling back to the default one.

```ts
async function openMic(deviceId?: string): Promise<MediaStream> {
  try {
    return await navigator.mediaDevices.getUserMedia({
      audio: deviceId ? { deviceId: { exact: deviceId } } : true,
    });
  } catch (e) {
    if ((e as DOMException).name === "NotAllowedError") showMicHelp();
    throw e;
  }
}
```

## Edge cases

- Dismissing the prompt rejects with `NotAllowedError` ("Permission dismissed") and asks again next time. Block rejects with "Permission denied" and stops asking until `appPermissions.request("microphone")`. The answer is kept across restarts.
- `video` rejects with `NotSupportedError`. A call with neither `audio` nor `video` rejects with a `TypeError`.
- `echoCancellation`, `noiseSuppression` and `autoGainControl` run only when the host installed capture processing; asking for them otherwise logs an advisory.

## Limitations

- No camera yet.

## Related

- [MediaDevices](media-devices.md)
- [MediaStream](media-stream.md)
