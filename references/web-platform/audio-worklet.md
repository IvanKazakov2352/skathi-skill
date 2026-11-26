# AudioWorklet

> Runs custom audio processing written in JavaScript inside a Web Audio graph.

Source: https://skathi.land/web-platform/audio-worklet/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/AudioWorklet

## Behavior

- Experimental. `audioContext.audioWorklet.addModule(url)` loads a file of `AudioWorkletProcessor` classes, and `new AudioWorkletNode(context, name, options)` makes a node that runs one, with `parameters`, a `port` in both directions, `processorOptions` and the `processorerror` event. The [audio worklets guide](../guides/audio-worklets.md) has an example and the Rust alternative.
- The processors of a context run on one thread with a JavaScript VM of its own. Its scope has the language, `AudioWorkletProcessor`, `registerProcessor`, `sampleRate`, `currentFrame`, `currentTime` and a `console`.
- Import the file with `?worklet`, or pass `new URL("./file.ts", import.meta.url)` to `addModule()`: the build bundles the file and what it imports into one script.

## Limitations

- A node has at most one input and one output. The input has two channels, the output two or one (`outputChannelCount`).
- A node's output reaches the graph at least 256 frames later than in a browser, and later still after its processor has fallen behind.
- A parameter has one value for each block: `parameters.name` always has length 1.
- Messages and `processorOptions` are copied and never transferred: numbers, strings, booleans, `null`, `undefined`, arrays, plain objects, `ArrayBuffer`s and typed arrays. Anything else throws `DataCloneError`. A processor's port has `postMessage` and `onmessage` only; the node's port is an `EventTarget` named `AudioWorkletPort`.
- A worklet file has no `fetch`, timers or `import()`, and in an app built with `--aot` it is interpreted.
- `OfflineAudioContext` has no worklet: `addModule()` rejects with `NotSupportedError`.

## Related

- [Web Audio](web-audio.md)
