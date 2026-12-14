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

## Types

### AnalyserNode

```ts
interface AnalyserNode extends AudioNode {
    fftSize: number;
    smoothingTimeConstant: number;
    minDecibels: number;
    maxDecibels: number;
    readonly frequencyBinCount: number;
    getByteFrequencyData(array: Uint8Array): void;
    getFloatFrequencyData(array: Float32Array): void;
    getByteTimeDomainData(array: Uint8Array): void;
    getFloatTimeDomainData(array: Float32Array): void;
}
```

### AudioBuffer

```ts
interface AudioBuffer {
    readonly numberOfChannels: number;
    readonly length: number;
    readonly sampleRate: number;
    readonly duration: number;
    getChannelData(channel: number): Float32Array;
    copyToChannel(source: Float32Array, channelNumber: number): void;
}
```

### AudioBufferSourceNode

```ts
interface AudioBufferSourceNode extends AudioNode {
    buffer: AudioBuffer | null;
    loop: boolean;
    loopStart: number;
    loopEnd: number;
    onended: (() => void) | null;
    start(when?: number, offset?: number, duration?: number): void;
    stop(when?: number): void;
}
```

### AudioDestinationNode

```ts
interface AudioDestinationNode extends AudioNode {
    /** The output device's channels; `channelCount` may be raised up to it. */
    readonly maxChannelCount: number;
}
```

### AudioListener

```ts
interface AudioListener {
    readonly positionX: AudioParam;
    readonly positionY: AudioParam;
    readonly positionZ: AudioParam;
    readonly forwardX: AudioParam;
    readonly forwardY: AudioParam;
    readonly forwardZ: AudioParam;
    readonly upX: AudioParam;
    readonly upY: AudioParam;
    readonly upZ: AudioParam;
}
```

### ChannelCountMode

```ts
type ChannelCountMode = "max" | "clamped-max" | "explicit";
```

### ChannelInterpretation

```ts
type ChannelInterpretation = "speakers" | "discrete";
```

### ChannelMergerNode

```ts
interface ChannelMergerNode extends AudioNode {
}
new ChannelMergerNode(context: AudioContext, options?: ChannelMergerOptions): ChannelMergerNode
```

### ChannelSplitterNode

```ts
interface ChannelSplitterNode extends AudioNode {
}
new ChannelSplitterNode(context: AudioContext, options?: ChannelSplitterOptions): ChannelSplitterNode
```

### ConvolverNode

```ts
interface ConvolverNode extends AudioNode {
    /** 1, 2 or 4 channels at the context's sample rate. */
    buffer: AudioBuffer | null;
    normalize: boolean;
}
new ConvolverNode(context: AudioContext, options?: ConvolverOptions): ConvolverNode
```

### DelayNode

```ts
interface DelayNode extends AudioNode {
    /** In a feedback loop the delay is at least 1024 frames. */
    readonly delayTime: AudioParam;
}
new DelayNode(context: AudioContext, options?: DelayOptions): DelayNode
```

### DynamicsCompressorNode

```ts
interface DynamicsCompressorNode extends AudioNode {
    readonly threshold: AudioParam;
    readonly knee: AudioParam;
    readonly ratio: AudioParam;
    readonly attack: AudioParam;
    readonly release: AudioParam;
    /** The gain reduction applied now, in dB: 0 or negative. */
    readonly reduction: number;
}
new DynamicsCompressorNode(context: AudioContext, options?: DynamicsCompressorOptions): DynamicsCompressorNode
```

### GainNode

```ts
interface GainNode extends AudioNode {
    readonly gain: AudioParam;
}
```

### HTMLMediaElement

```ts
interface HTMLMediaElement extends HTMLElement {
    src: string;
    currentTime: number;
    readonly duration: number;
    readonly paused: boolean;
    readonly ended: boolean;
    readonly seeking: boolean;
    readonly readyState: number;
    volume: number;
    muted: boolean;
    playbackRate: number;
    loop: boolean;
    autoplay: boolean;
    controls: boolean;
    readonly error: MediaError | null;
    load(): void;
    play(): Promise<void>;
    pause(): void;
    canPlayType(type: string): "" | "maybe" | "probably";
    readonly HAVE_NOTHING: 0;
    readonly HAVE_METADATA: 1;
    readonly HAVE_CURRENT_DATA: 2;
    readonly HAVE_FUTURE_DATA: 3;
    readonly HAVE_ENOUGH_DATA: 4;
}
new HTMLMediaElement(): HTMLMediaElement
readonly HTMLMediaElement.HAVE_NOTHING: 0
readonly HTMLMediaElement.HAVE_METADATA: 1
readonly HTMLMediaElement.HAVE_CURRENT_DATA: 2
readonly HTMLMediaElement.HAVE_FUTURE_DATA: 3
readonly HTMLMediaElement.HAVE_ENOUGH_DATA: 4
```

### MediaElementAudioSourceNode

```ts
interface MediaElementAudioSourceNode extends AudioNode {
    readonly mediaElement: HTMLMediaElement;
}
new MediaElementAudioSourceNode(context: AudioContext, options: { mediaElement: HTMLMediaElement; }): MediaElementAudioSourceNode
```

### OscillatorNode

```ts
interface OscillatorNode extends AudioNode {
    /** `"custom"` is read-only: `setPeriodicWave()` sets it. */
    type: string;
    readonly frequency: AudioParam;
    readonly detune: AudioParam;
    onended: (() => void) | null;
    start(when?: number): void;
    stop(when?: number): void;
    setPeriodicWave(periodicWave: PeriodicWave): void;
}
```

### PannerNode

```ts
interface PannerNode extends AudioNode {
    panningModel: PanningModelType;
    distanceModel: DistanceModelType;
    readonly positionX: AudioParam;
    readonly positionY: AudioParam;
    readonly positionZ: AudioParam;
    readonly orientationX: AudioParam;
    readonly orientationY: AudioParam;
    readonly orientationZ: AudioParam;
    refDistance: number;
    maxDistance: number;
    rolloffFactor: number;
    coneInnerAngle: number;
    coneOuterAngle: number;
    coneOuterGain: number;
}
```

### PeriodicWave

```ts
interface PeriodicWave {
}
new PeriodicWave(context: AudioContext, options?: PeriodicWaveOptions): PeriodicWave
```

### PeriodicWaveConstraints

```ts
interface PeriodicWaveConstraints {
    disableNormalization?: boolean;
}
```

### SkNativeAudioProcessorName

```ts
type SkNativeAudioProcessorName = "peak-meter-stereo" | "peak-meter-mono" | "stereo-to-mono" | "input-gate";
```

### SkNativeAudioWorkletNode

```ts
interface SkNativeAudioWorkletNode extends AudioNode {
    readonly processorName: SkNativeAudioProcessorName;
    readonly parameters: ReadonlyMap<string, AudioParam>;
    readonly port: SkNativeAudioWorkletPort;
}
```

### SkNativeAudioWorkletOptions

```ts
interface SkNativeAudioWorkletOptions {
    numberOfInputs?: 1;
    numberOfOutputs?: 1;
    outputChannelCount?: [
        2
    ];
    channelCount?: 2;
    channelCountMode?: "explicit";
    channelInterpretation?: "speakers" | "discrete";
    parameterData?: Record<string, number>;
}
```

### SkRedStreamSourceNode

A native stream source: blocks pushed from JS or Rust play without a worklet. Not web API.

```ts
interface SkRedStreamSourceNode extends AudioNode {
    readonly streamId: number;
    push(block: Float32Array): number;
    readonly queuedSeconds?: number;
    readonly ready: boolean;
    readonly underflowed: boolean;
    readonly overflowed: boolean;
    /** Makes a late native push report NotReady rather than dangle. Probe before use. */
    close?(): void;
}
```

### SkRedStreamSourceOptions

```ts
interface SkRedStreamSourceOptions {
    sampleRate?: number;
    channelCount?: number;
    latencySeconds?: number;
    capacitySeconds?: number;
}
```

### SkSpatialAudioStatus

`AudioContext.spatialAudio`: whether `"spatial"` panners render as spatial audio objects. Not web API.

```ts
interface SkSpatialAudioStatus {
    /** A spatial renderer has the context's output. */
    readonly active: boolean;
    /** A panner of the context asked for `"spatial"`. */
    readonly requested: boolean;
    /** `"windows-sonic"`, `"dolby-atmos-headphones"`, `"dts-headphone-x"`, …; `null` while inactive. */
    readonly format: string | null;
    readonly maxObjects: number;
    readonly objectsInUse: number;
    /** Why a requested spatial output is not active; its panners render with HRTF meanwhile. */
    readonly reason: string | null;
}
```

### StereoPannerNode

```ts
interface StereoPannerNode extends AudioNode {
    readonly pan: AudioParam;
}
```

### WaveShaperNode

```ts
interface WaveShaperNode extends AudioNode {
    curve: Float32Array | null;
    oversample: OverSampleType;
}
new WaveShaperNode(context: AudioContext, options?: WaveShaperOptions): WaveShaperNode
```

## Related

- [getUserMedia](get-user-media.md)
- [Spatial audio](spatial-audio.md)
- [AudioWorklet](audio-worklet.md)
