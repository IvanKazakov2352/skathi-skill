# Spatial audio

> Renders `PannerNode`s as Windows Sonic, Dolby Atmos or DTS audio objects.

Source: https://skathi.land/web-platform/spatial-audio/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: supported, macOS: planned, Linux: planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Behavior

- `panner.panningModel = 'spatial'` hands the panner to the system's spatial sound renderer (`ISpatialAudioClient`) as a dynamic audio object: the renderer gets its signal before panning, its position relative to the listener and its distance and cone gain, and does the 3D rendering itself.
- The rest of the graph plays in the renderer's static bed, up to 7.1.4, on the device `setSinkId()` chose.
- Dolby Atmos for Headphones ignores the position of dynamic objects, so on that format Skathi pans each `'spatial'` panner across the 7.1.4 bed itself, between the two nearest speakers of a layer and between ear level and the heights by elevation.
- `audioContext.spatialAudio` reports `{ active, requested, format, maxObjects, objectsInUse, reason }`. `format` names the renderer (`windows-sonic`, `dolby-atmos-headphones`, `dolby-atmos-home-theater`, `dolby-atmos-speakers`, `dts-headphone-x`, `dts-x-ultra`, `dts-x-home-theater`).
- A context switches to the spatial renderer when its first panner asks for `'spatial'`. Contexts without one play through the ordinary output, as in a browser.

## Examples

### Place a sound around the listener

Write `'spatial'` only where Skathi runs, or guard it: browsers ignore the value and keep the previous model.

```ts
const audio = new AudioContext();
const panner = audio.createPanner();
panner.panningModel = "spatial"; // HRTF wherever no spatial renderer takes it
panner.positionX.value = 2;
panner.positionZ.value = -1;
source.connect(panner).connect(audio.destination);

const status = audio.spatialAudio;
if (status?.active) console.log(`${status.format}: ${status.objectsInUse}/${status.maxObjects} objects`);
else if (status?.requested) console.log("spatial audio is off:", status.reason);
```

## Edge cases

- Turning the spatial sound format off or switching the output device while a context plays reopens its output: the context carries on, its panners render with HRTF or on the new renderer, and `spatialAudio` follows.
- `spatialAudio` is read fresh each time; it is a plain object, not live.
- Setting `panningModel` back to `'HRTF'` or `'equalpower'` frees the panner's object for the next panner waiting for one.

## Limitations

- Windows only, and only with a spatial sound format on for the device (Sound settings › Spatial sound). Without one, on macOS and Linux, and when the renderer fails, `'spatial'` panners render with HRTF and `spatialAudio.reason` says why; the reason is also logged once.
- The renderer has a limited number of objects (`spatialAudio.maxObjects`, often 15 to 32, shared with other apps; Skathi asks for at most 64). Panners past the limit, or whose object the renderer takes back, render with HRTF.
- An object leaves the graph at its panner. The `GainNode`s between the panner and the destination still scale it (the loudest path counts), and `suspend()` and a panner connected to no destination silence it, but other nodes after the panner (filters, analysers, stream destinations) do not see its sound. Put effects before the panner.
- A stereo input is mixed to mono for its object.
- Off with the `spatial-audio` Cargo feature off; `'spatial'` is then an invalid value and ignored.

## Related

- [Web Audio](web-audio.md)
