# AudioWorklet

> Runs custom audio processing written in JavaScript inside a Web Audio graph.

Source: https://skathi.land/web-platform/audio-worklet/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/AudioWorklet
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/audio/worklet_node.rs)

## Syntax

```ts
interface AudioWorklet {
    addModule(moduleURL: string | URL): Promise<void>;
}
```

## Behavior

- Experimental. `audioContext.audioWorklet.addModule(url)` loads a file of `AudioWorkletProcessor` classes, and `new AudioWorkletNode(context, name, options)` makes a node that runs one, with `parameters`, a `port` in both directions, `processorOptions` and the `processorerror` event. The [audio worklets guide](../guides/audio-worklets.md) has an example and the Rust alternative.
- The processors of a context run on one thread with a JavaScript VM of its own. Its scope has the language, `AudioWorkletProcessor`, `registerProcessor`, `sampleRate`, `currentFrame`, `currentTime` and a `console`.
- Import the file with `?worklet`, or pass `new URL("./file.ts", import.meta.url)` to `addModule()`: the build bundles the file and what it imports into one script.

## Limitations

- A node has at most one input and one output. The input has two channels, the output two or one (`outputChannelCount`).
- A node's output reaches the graph at least 256 frames later than in a browser, and later still after its processor has fallen behind.
- A parameter has one value for each block: `parameters.name` always has length 1.
- Messages and `processorOptions` are copied and never transferred: numbers, strings, booleans, `null`, `undefined`, arrays, plain objects, `ArrayBuffer`s and typed arrays. Anything else throws `DataCloneError`. A processor's port has `postMessage` and `onmessage` only; the node's port is an `EventTarget` named `AudioWorkletPort`.
- A worklet file has no `fetch`, timers or `import()`. In an app built with `--aot` on Windows, the first module a context loads runs from a native image of its own; later modules of that context are interpreted.
- `OfflineAudioContext` has no worklet: `addModule()` rejects with `NotSupportedError`.

## Types

### AudioParam

```ts
// Web Audio.
interface AudioParam {
    value: number;
    setValueAtTime(value: number, startTime: number): AudioParam;
    linearRampToValueAtTime(value: number, endTime: number): AudioParam;
    exponentialRampToValueAtTime(value: number, endTime: number): AudioParam;
    setTargetAtTime(target: number, startTime: number, timeConstant: number): AudioParam;
    cancelScheduledValues(cancelTime: number): AudioParam;
}
```

### AudioWorkletNodeOptions

```ts
interface AudioWorkletNodeOptions {
    numberOfInputs?: 0 | 1;
    numberOfOutputs?: 0 | 1;
    outputChannelCount?: [
        1 | 2
    ];
    parameterData?: Record<string, number>;
    processorOptions?: unknown;
}
```

### AudioWorkletPort

```ts
interface AudioWorkletPort extends EventTarget {
    onmessage: ((event: SkNativeAudioMessage) => void) | null;
    postMessage(message: unknown): void;
    start(): void;
    close(): void;
}
```

### AudioWorkletProcessorConstructor

```ts
interface AudioWorkletProcessorConstructor {
    new (options: AudioWorkletNodeOptions): AudioWorkletProcessor & {
        process(inputs: Float32Array[][], outputs: Float32Array[][], parameters: Record<string, Float32Array>): boolean;
    };
    readonly parameterDescriptors?: AudioParamDescriptor[];
}
```

## Related

- [Web Audio](web-audio.md)
