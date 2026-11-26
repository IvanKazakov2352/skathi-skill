# Web Audio

> Processes and synthesizes audio in a graph of nodes.

Source: https://skathi.land/web-platform/web-audio/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/AudioContext

## Behavior

- Multichannel graphs follow the spec: `channelCount`, `channelCountMode` and `channelInterpretation` on every node, with the speaker up- and down-mix rules for mono, stereo, quad and 5.1 and discrete mixing otherwise, up to 32 channels.
- `destination.maxChannelCount` is the output device's channel count. Raising `destination.channelCount` (up to it) plays each channel on its speaker, so a 5.1 or 7.1 graph plays as such on a 5.1 or 7.1 device; a narrower destination is mixed up onto the device's layout.
- `ChannelSplitterNode`, `ChannelMergerNode` and decoded `AudioBuffer`s keep their real channel counts.
- `BiquadFilterNode` filters up to 32 channels. A `MediaStreamAudioDestinationNode` starts in stereo and carries up to 32 channels when its `channelCount` is increased.
- `createMediaElementSource(element)` routes audio from an `<audio>` or `<video>` element through the graph. Connect the graph to `context.destination` to hear it.
- `DelayNode`, `WaveShaperNode`, `DynamicsCompressorNode`, `ConvolverNode` and `PeriodicWave` are there. Every node and `AudioBuffer` can be made by its constructor, `new GainNode(context, options)`, as well as by the factory on the context, and answers its `context`. `ConstantSourceNode`, `IIRFilterNode` and `OfflineAudioContext` are there too, and contexts and nodes are `EventTarget`s (`statechange`, `ended`, `complete`). A `ConvolverNode` takes mono, stereo and four-channel impulse responses and adds no latency.
- `suspend()` stops rendering and `currentTime`; `resume()` goes on from the same time.
- On a machine with no audio output a context runs silently, as in a browser: `currentTime` moves, sources end and analysers and worklets see the signal. It moves to a device when the system gets a default output. A device chosen with `setSinkId()` that is gone is still an error.

## Examples

### Play a notification chime

```ts
const audio = new AudioContext();
const chime = await audio.decodeAudioData(await (await fetch("assets/sounds/chime.wav")).arrayBuffer());

function playChime(volume = 0.6) {
  const source = audio.createBufferSource();
  const gain = audio.createGain();
  gain.gain.value = volume;
  source.buffer = chime;
  source.connect(gain);
  gain.connect(audio.destination);
  source.start();
}
```

### Show a microphone level meter

```ts
const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
const audio = new AudioContext();
const analyser = audio.createAnalyser();
analyser.fftSize = 256;
audio.createMediaStreamSource(stream).connect(analyser);
const samples = new Float32Array(analyser.fftSize);

function meter() {
  analyser.getFloatTimeDomainData(samples);
  const rms = Math.sqrt(samples.reduce((sum, v) => sum + v * v, 0) / samples.length);
  level.value = Math.min(1, rms * 4);
  requestAnimationFrame(meter);
}
meter();
```

### Fade the music out over two seconds

```ts
function fadeOut(music: GainNode, seconds = 2) {
  const now = music.context.currentTime;
  music.gain.setValueAtTime(music.gain.value, now);
  music.gain.linearRampToValueAtTime(0, now + seconds);
}
```

### Play a 5.1 track on a surround system

```ts
const audio = new AudioContext();
const track = await audio.decodeAudioData(await (await fetch("assets/sounds/intro-5.1.flac")).arrayBuffer());
// 6 on a 5.1 device; a stereo device keeps 2 and the track is mixed down.
audio.destination.channelCount = Math.min(track.numberOfChannels, audio.destination.maxChannelCount);
const source = audio.createBufferSource();
source.buffer = track;
source.connect(audio.destination);
source.start();
```

## Edge cases

- `destination.channelCount` above `maxChannelCount` throws `IndexSizeError`; `channelCount` 0 or above 32 on any node throws `NotSupportedError`.
- `start`, `stop` and parameter automation take effect on the first frame at or after the requested time, not on the exact sample.
- Connecting nodes of two different `AudioContext`s throws `InvalidAccessError`.
- `createMediaElementSource(element)` routes the element's audio to the graph. Connect the node to `context.destination` for playback. Creating a second source for the same element throws `InvalidStateError`.
- `decodeAudioData` rejects with `EncodingError` for empty or undecodable data.

## Limitations

- `OfflineAudioContext` renders in one piece: `suspend(time)` and `resume()` reject with `NotSupportedError`. Scheduled starts, stops and parameter changes land on the 128-frame block they fall in. It is an `instanceof AudioContext`.
- A `ConstantSourceNode` or any other node cannot be connected to an `AudioParam`. An `IIRFilterNode` filters at most 2 channels.
- A feedback loop needs a `DelayNode` in it, as in the spec, but the delay of a node in a loop is at least 1024 frames (about 21 ms at 48 kHz), not 128. Outside a loop any `delayTime` down to 0 is exact.
- `AudioParam` values are applied once per frame and smoothed, so `delayTime` glides to a new value and audio-rate modulation of a parameter is not possible.
- `DynamicsCompressorNode` follows the spec's parameters, look-ahead and make-up gain, but its knee and release curves are not Chromium's, so the same settings sound slightly different.
- A `PeriodicWave` keeps at most 1023 partials.
- `statechange` fires after the promise of `suspend()`, `resume()` or `close()` has resolved, and once after a context is made, which starts running.
- `fftSize` above 4096 throws a `TypeError`.
- `PannerNode` and `StereoPannerNode` accept up to two input channels. A larger `channelCount` throws `NotSupportedError`.
- On macOS, routing a media element through Web Audio requires file-based media, including files served over HTTP. AVFoundation audio mixes do not support HTTP Live Streaming (HLS) playlists.

## Related

- [getUserMedia](get-user-media.md)
- [Spatial audio](spatial-audio.md)
- [AudioWorklet](audio-worklet.md)
