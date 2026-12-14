# Web platform coverage

> Browser-compatible APIs, native platform services, and the boundaries of the Skathi runtime.

Source: https://skathi.land/web-platform/

What a Skathi app can use from the web platform, what is coming, and what is not. CSS has its own
page: [CSS coverage](css.md).

Every API has its own page: the support on Windows, macOS and Linux, the release it arrived in, how it
differs from a browser, and a link to MDN for the standard behavior.

## Language and scheduling

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`setTimeout`](web-platform/set-timeout.md) | Supported | all | 0.2.0 |  |
| [`setInterval`](web-platform/set-interval.md) | Supported | all | 0.2.0 |  |
| [`queueMicrotask`](web-platform/queue-microtask.md) | Supported | all | 0.2.0 |  |
| [`requestAnimationFrame`](web-platform/request-animation-frame.md) | Supported | all | 0.2.0 |  |
| [`requestIdleCallback`](web-platform/request-idle-callback.md) | Supported | all | 0.2.0 |  |
| [`structuredClone`](web-platform/structured-clone.md) | Supported | all | 0.2.0 |  |
| [`reportError`](web-platform/report-error.md) | Supported | all | 0.2.0 |  |
| [`ErrorEvent`](web-platform/error-event.md) | Supported | all | 0.2.0 |  |
| [`onerror`](web-platform/onerror.md) | Partial | all | 0.2.0 | Only `reportError` and the `ResizeObserver` loop error reach it. An exception thrown by an event listener, a timer, `requestAnimationFrame` or an idle callback goes to the host's error log instead. It runs after every listener added with `addEventListener("error", ...)`, wherever it was assigned. |
| [`performance.now()`](web-platform/performance-now.md) | Supported | all | 0.2.0 |  |
| [`performance.timeOrigin`](web-platform/performance-time-origin.md) | Supported | all | 0.2.0 |  |
| [`performance.memory`](web-platform/performance-memory.md) | Supported | all | 0.11.0 |  |
| [`performance.mark`](web-platform/performance-mark.md) | Not planned | all |  |  |
| [`performance.measure`](web-platform/performance-measure.md) | Not planned | all |  |  |
| [`PerformanceObserver`](web-platform/performance-observer.md) | Not planned | all |  |  |
| [`Web Workers`](web-platform/web-workers.md) | Supported | all | 0.12.0 | A worker has no DOM, `localStorage`, clipboard, Web Audio, canvas, `OffscreenCanvas` or native modules. Importing `skathi:app`, `serial` or another module that is only on the page stops the build. A worker's script is a file of the app, a `blob:` URL or a `data:` URL. A network URL throws a `SecurityError`. Starting a worker takes about 50 to 60 ms, and an idle worker holds about 18 MB. At most 32 run at once; further ones start as others end. No `SharedArrayBuffer` shared between workers, no `Atomics.wait`, and streams cannot be transferred. |
| [`SharedWorker`](web-platform/shared-worker.md) | On hold | all |  | On hold: an app's windows share one realm, so one `Worker` already serves all of them. A `?sharedworker` import or `new SharedWorker(new URL(…))` builds, and constructing it throws a `NotSupportedError`. Start a `Worker` and share it between the app's windows. |
| [`MessageChannel`](web-platform/message-channel.md) | Supported | all | 0.12.0 |  |
| [`BroadcastChannel`](web-platform/broadcast-channel.md) | Supported | all | 0.2.0 |  |

## DOM and events

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Elements and attributes`](web-platform/elements-and-attributes.md) | Supported | all | 0.2.0 |  |
| [`<input type=color>`](web-platform/input-type-color.md) | Supported | all | 0.5.0 | No eyedropper. |
| [`HTMLInputElement.showPicker()`](web-platform/html-input-element-show-picker.md) | Supported | all | 0.5.0 | Other input types have no picker: the call does nothing, with an advisory. |
| [`showpicker`](web-platform/showpicker.md) | Supported | all | 0.5.0 |  |
| [`getComputedStyle`](web-platform/get-computed-style.md) | Partial | all | 0.2.0 | Only a set of properties is published: `display`, `position`, `visibility`, `overflow`, `overflow-x`, `overflow-y`, `opacity`, `z-index`, `pointer-events`, `transform`, `backdrop-filter`, `animation-name`, `animation-duration`, `animation-delay`, `animation-fill-mode`, `transition-property`, `transition-duration`, `transition-delay`, `width`, `height`, `padding-*`, `margin-*`, `border-*-width`, `direction`, `font-size`, `color`, `text-shadow` and every custom property. Any other property reads `""`, with an advisory. `translate`, `rotate`, `scale`, `perspective`, `filter` and `contain` always read `none`, `will-change` and `scrollbar-gutter` read `auto`, `container-type` reads `normal` and `direction` reads `ltr`. |
| [`elementFromPoint`](web-platform/element-from-point.md) | Supported | all | 0.2.0 |  |
| [`scrollIntoView`](web-platform/scroll-into-view.md) | Supported | all | 0.2.0 |  |
| [`Event`](web-platform/event.md) | Supported | all | 0.2.0 |  |
| [`CustomEvent`](web-platform/custom-event.md) | Supported | all | 0.2.0 |  |
| [`EventTarget`](web-platform/event-target.md) | Partial | all | 0.2.0 | On an element, the `signal` option is ignored: aborting it leaves the listener in place, so call `removeEventListener`. On `window` and `document` it works. On an element, `addEventListener` with an all-lowercase name the host never delivers, such as `"beforeclose"`, adds nothing and logs an advisory. Name custom events with a dash, a dot or a capital, such as `"before-close"`. A template listener such as `@before-close` on a native element is dropped with an advisory. Add it with `addEventListener`, or use a component `emit`. |
| [`UIEvent`](web-platform/ui-event.md) | Supported | all | 0.2.0 |  |
| [`MouseEvent`](web-platform/mouse-event.md) | Supported | all | 0.2.0 |  |
| [`PointerEvent`](web-platform/pointer-event.md) | Partial | all | 0.2.0 | Events from the host come from the mouse (`pointerType` `"mouse"`, `pointerId` `1`), a pen (`"pen"`, `pointerId` `2`) or a finger (`"touch"`, a `pointerId` of its own per contact). The mouse and the pen are always primary; of the fingers, the first contact of a touch sequence is. A mouse reports pressure `0.5` while a button is down and `0` on release. A macOS Force Touch trackpad also reports measured pressure during a press. `width` and `height` are a finger's contact size where the touch screen reports it, and `1` otherwise and for the mouse and the pen. |
| [`PointerEvent.pointerType`](web-platform/pointer-event-pointer-type.md) | Partial | all | 0.5.0 | On macOS and on Linux under X11 the host delivers no touch input; `"touch"` comes on Windows and under Wayland. X11 support is on its way out of Skathi, so its touch (XInput2) will not be built. On Linux under X11, a pen moves the core pointer and arrives as the mouse. |
| [`PointerEvent.pressure`](web-platform/pointer-event-pressure.md) | Partial | Windows, macOS, Linux | 0.5.0 | On Linux under X11, a pen arrives as the mouse and reads `0.5` while pressed. |
| [`PointerEvent.tangentialPressure`](web-platform/pointer-event-tangential-pressure.md) | Partial | Windows, macOS, Linux | 0.5.0 | On Windows, pen input has no barrel pressure, so it is always `0`. On Linux under X11, a pen arrives as the mouse and reads `0`. |
| [`PointerEvent.tiltX`](web-platform/pointer-event-tilt-x.md) | Partial | Windows, macOS, Linux | 0.5.0 | On Linux under X11, a pen arrives as the mouse and reads `0`. |
| [`PointerEvent.altitudeAngle`](web-platform/pointer-event-altitude-angle.md) | Partial | Windows, macOS, Linux | 0.5.0 | On Linux under X11, a pen arrives as the mouse and reads π/2 and `0`. |
| [`PointerEvent.twist`](web-platform/pointer-event-twist.md) | Partial | Windows, macOS, Linux | 0.5.0 | On Linux under X11, a pen arrives as the mouse and reads `0`. |
| [`PointerEvent.getCoalescedEvents()`](web-platform/pointer-event-get-coalesced-events.md) | Supported | all | 0.5.0 | A mouse reading's `timeStamp` is when the host received the move, not a hardware time. |
| [`PointerEvent.getPredictedEvents()`](web-platform/pointer-event-get-predicted-events.md) | Supported | all | 0.5.0 |  |
| [`pointerrawupdate`](web-platform/pointerrawupdate.md) | Not planned | all |  | Read every reading since the last frame, each with its own `timeStamp`, from `getCoalescedEvents()` on `pointermove`. |
| [`KeyboardEvent`](web-platform/keyboard-event.md) | Partial | all | 0.2.0 | Desktop keydown and keyup report the layout's `key`, the physical `code`, and the held modifier flags. `location` distinguishes left (1), right (2), and keypad (3) keys. Other keys use 0. Held keydown events set `repeat`. Legacy `keyCode` and `charCode` are unavailable. |
| [`WheelEvent`](web-platform/wheel-event.md) | Supported | all | 0.2.0 |  |
| [`GestureEvent`](web-platform/gesture-event.md) | Partial | all | 0.6.0 | The native input backends currently report rotation as 0. |
| [`FocusEvent`](web-platform/focus-event.md) | Supported | all | 0.2.0 |  |
| [`InputEvent`](web-platform/input-event.md) | Supported | all | 0.2.0 |  |
| [`DragEvent`](web-platform/drag-event.md) | Supported | all | 0.2.0 |  |
| [`TouchEvent`](web-platform/touch-event.md) | Partial | Windows, Linux | 0.2.0 | `touchstart` fires after a text field has handled the press: it has taken focus and placed its caret, and cancelling `touchstart` does not undo that, unlike in Chrome. Elsewhere a cancelled `touchstart` keeps focus where it was, clears `:active`, and leaves a range input's thumb and a closed `<select>` as they were. A finger panning a `<textarea>` or `<sk-editor>` scrolls the page or container around it, not the field. macOS has no touch input: Macs have no touch screens, so no `TouchEvent` comes from the host there (see Touch hardware). On Linux it comes only under Wayland: X11 support is on its way out of Skathi, so X11 touch (XInput2) will not be built. `altitudeAngle`, `azimuthAngle` and `touchType` keep their defaults. |
| [`Touch hardware`](web-platform/touch-hardware.md) | Partial | Windows, Linux | 0.2.0 | No touch input on macOS. Raw trackpad contacts (`NSTouch`) are positions on the trackpad, not on the window, and no browser exposes them as touches, so they are not delivered. On Linux touch comes only under Wayland. |
| [`inputmode`](web-platform/inputmode.md) | Partial | Windows, Linux | 0.2.0 | Which layouts the touch keyboard actually offers for each scope is up to Windows. Which layouts a Linux on-screen keyboard offers is up to it. X11 gets none of this. macOS has no touch keyboard, so the attribute changes nothing there. |
| [`ResizeObserver`](web-platform/resize-observer.md) | Partial | all | 0.2.0 | `contentRect`, `contentBoxSize` and `borderBoxSize` all report the border box, and `contentRect` is at `(0, 0)`. |
| [`IntersectionObserver`](web-platform/intersection-observer.md) | Partial | all | 0.2.0 | Only the `root` clips: a target scrolled out of an inner scroll container but still inside the window reads as intersecting. Pass that container as `root`. |
| [`MutationObserver`](web-platform/mutation-observer.md) | Partial | all | 0.2.0 | `characterData` is not observed. |
| [`Selection`](web-platform/selection.md) | Supported | all | 0.2.0 |  |
| [`Range`](web-platform/range.md) | Partial | all | 0.2.0 | A `Range` is static: DOM changes after it was set do not move its boundaries. `getClientRects()` and `getBoundingClientRect()` return element boxes, not the boxes of the selected glyphs. |
| [`contenteditable`](web-platform/contenteditable.md) | Not planned | all |  | `isContentEditable`, `document.execCommand()` and `document.designMode` do not exist. Editors built on contenteditable do not work: CodeMirror, ProseMirror, Tiptap, Lexical, Quill, Slate and the like. For formatted text use [`<sk-editor>`](elements/sk-editor.md): marks, inline elements as atoms, line blocks and transactions, with IME, undo and the clipboard. For plain text use `<input>` or `<textarea>`. |
| [`matchMedia`](web-platform/match-media.md) | Supported | all | 0.2.0 |  |
| [`Fullscreen API`](web-platform/fullscreen-api.md) | Supported | all | 0.2.0 |  |
| [`Web Animations`](web-platform/web-animations.md) | Supported | all | 0.2.0 |  |
| [`View Transitions`](web-platform/view-transitions.md) | Partial | all | 0.2.0 | Same-document transitions only, in the main window. |
| [`Smooth scrolling`](web-platform/smooth-scrolling.md) | Supported | all | 0.2.0 |  |
| [`Pointer Lock`](web-platform/pointer-lock.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux, X11 only. |
| [`FontFace`](web-platform/font-face.md) | Supported | all | 0.2.0 |  |
| [`document.fonts`](web-platform/document-fonts.md) | Supported | all | 0.2.0 |  |
| [`XMLSerializer`](web-platform/xml-serializer.md) | Supported | all | 0.2.0 |  |
| [`DOMParser`](web-platform/dom-parser.md) | Not planned | all |  |  |
| [`Custom elements`](web-platform/custom-elements.md) | Not planned | all |  | Use Vue components. |
| [`Shadow DOM`](web-platform/shadow-dom.md) | Not planned | all |  | Use Vue components. |
| [`alert`](web-platform/alert.md) | Not planned | all |  | Ask in the app's own UI, such as a Vue component with `role="dialog"`. |
| [`confirm`](web-platform/confirm.md) | Not planned | all |  | Ask in the app's own UI, such as a Vue component with `role="dialog"`. |
| [`prompt`](web-platform/prompt.md) | Not planned | all |  | Ask in the app's own UI, such as a Vue component with `role="dialog"`. |
| [`window.open`](web-platform/window-open.md) | Partial | all | 0.2.0 | A second window is `<SkWindow>`. |

## Networking

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`fetch`](web-platform/fetch.md) | Supported | all | 0.2.0 | Response bodies are buffered: `res.body` streams a body that has already arrived in full. A `ReadableStream` body is refused with a `TypeError` by `fetch`, `new Request()` and `new Response()`. Collect the chunks into a `Blob` and send that. |
| [`Request`](web-platform/request.md) | Supported | all | 0.2.0 | A `ReadableStream` body is refused with a `TypeError` by `fetch`, `new Request()` and `new Response()`. Collect the chunks into a `Blob` and send that. |
| [`Response`](web-platform/response.md) | Supported | all | 0.2.0 | Response bodies are buffered: `res.body` streams a body that has already arrived in full. A `ReadableStream` body is refused with a `TypeError` by `fetch`, `new Request()` and `new Response()`. Collect the chunks into a `Blob` and send that. Reading `res.body` marks the body used at once, so a later `res.text()` or `res.json()` rejects. |
| [`Headers`](web-platform/headers.md) | Supported | all | 0.2.0 |  |
| [`XMLHttpRequest`](web-platform/xml-http-request.md) | Supported | all | 0.2.0 |  |
| [`WebSocket`](web-platform/web-socket.md) | Supported | all | 0.2.0 |  |
| [`WebSocketStream`](web-platform/web-socket-stream.md) | Supported | all | 0.2.0 |  |
| [`EventSource`](web-platform/event-source.md) | Supported | all | 0.2.0 |  |
| [`URL`](web-platform/url.md) | Supported | all | 0.2.0 | `URL.parse()` is missing: check with `URL.canParse()`, then call `new URL()`. |
| [`URLSearchParams`](web-platform/url-search-params.md) | Supported | all | 0.2.0 |  |
| [`URLPattern`](web-platform/url-pattern.md) | Partial | all | 0.2.0 | Custom groups use Rust `regex` syntax: lookaround and backreferences are a `TypeError`. |
| [`Accept-Language`](web-platform/accept-language.md) | Supported | all | 0.2.0 |  |
| [`navigator.sendBeacon`](web-platform/navigator-send-beacon.md) | Not planned | all |  |  |
| [`navigator.connection`](web-platform/navigator-connection.md) | Partial | all | 0.2.0 | `effectiveType`, `downlink`, `downlinkMax` and `rtt` are absent: they need measurements of the connection, which Skathi does not make. `saveData` is absent: it is the user's choice to save data, which is not what the connection's cost says. For a connection billed by use, read `metered` from [skathi:network](std/network.md). |
| [`Service workers`](web-platform/service-workers.md) | Not planned | all |  |  |
| [`Cache API`](web-platform/cache-api.md) | Not planned | all |  |  |

## Streams, binary data and encoding

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`ReadableStream`](web-platform/readable-stream.md) | Partial | all | 0.2.0 | Byte streams are not supported: `type: "bytes"` and `getReader({ mode: "byob" })` throw a `TypeError`. Enqueue `Uint8Array` chunks on a default stream instead. |
| [`WritableStream`](web-platform/writable-stream.md) | Supported | all | 0.2.0 |  |
| [`TransformStream`](web-platform/transform-stream.md) | Supported | all | 0.2.0 |  |
| [`ByteLengthQueuingStrategy`](web-platform/byte-length-queuing-strategy.md) | Supported | all | 0.2.0 |  |
| [`CountQueuingStrategy`](web-platform/count-queuing-strategy.md) | Supported | all | 0.2.0 |  |
| [`CompressionStream`](web-platform/compression-stream.md) | Supported | all | 0.2.0 |  |
| [`DecompressionStream`](web-platform/decompression-stream.md) | Supported | all | 0.2.0 |  |
| [`TextEncoder`](web-platform/text-encoder.md) | Supported | all | 0.2.0 |  |
| [`TextDecoder`](web-platform/text-decoder.md) | Supported | all | 0.2.0 |  |
| [`atob`](web-platform/atob.md) | Supported | all | 0.2.0 |  |
| [`btoa`](web-platform/btoa.md) | Supported | all | 0.2.0 |  |
| [`Blob`](web-platform/blob.md) | Supported | all | 0.2.0 |  |
| [`File`](web-platform/file.md) | Supported | all | 0.2.0 |  |
| [`FileList`](web-platform/file-list.md) | Supported | all | 0.2.0 |  |
| [`FileReader`](web-platform/file-reader.md) | Supported | all | 0.2.0 |  |
| [`FormData`](web-platform/form-data.md) | Partial | all | 0.2.0 | `new FormData(form)` throws a `TypeError`: build the entries with `append`. |
| [`AbortController`](web-platform/abort-controller.md) | Supported | all | 0.2.0 |  |
| [`AbortSignal`](web-platform/abort-signal.md) | Supported | all | 0.2.0 |  |
| [`crypto.getRandomValues`](web-platform/crypto-get-random-values.md) | Supported | all | 0.2.0 |  |
| [`crypto.randomUUID`](web-platform/crypto-random-uuid.md) | Supported | all | 0.2.0 |  |
| [`SubtleCrypto`](web-platform/subtle-crypto.md) | Partial | all | 0.2.0 | `sign`, `encrypt`, `importKey`, `generateKey` and the other methods are not defined. |

## Storage and files

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`localStorage`](web-platform/local-storage.md) | Supported | all | 0.2.0 |  |
| [`sessionStorage`](web-platform/session-storage.md) | Supported | all | 0.2.0 |  |
| [`IndexedDB`](web-platform/indexed-db.md) | Supported | all | 0.2.0 |  |
| [`navigator.storage`](web-platform/navigator-storage.md) | Supported | all | 0.2.0 |  |
| [`File System Access`](web-platform/file-system-access.md) | Supported | all | 0.2.0 |  |
| [`<input type=file>`](web-platform/input-type-file.md) | Supported | all | 0.2.0 |  |
| [`<a download>`](web-platform/a-download.md) | Supported | all | 0.2.0 |  |
| [`navigator.locks`](web-platform/navigator-locks.md) | Not planned | all |  |  |

## Graphics and media

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Canvas 2D`](web-platform/canvas-2d.md) | Supported | all | 0.2.0 |  |
| [`OffscreenCanvas`](web-platform/offscreen-canvas.md) | Supported | all | 0.2.0 |  |
| [`Path2D`](web-platform/path2d.md) | Supported | all | 0.2.0 |  |
| [`ImageData`](web-platform/image-data.md) | Supported | all | 0.2.0 |  |
| [`ImageBitmap`](web-platform/image-bitmap.md) | Supported | all | 0.2.0 |  |
| [`createImageBitmap`](web-platform/create-image-bitmap.md) | Partial | all | 0.2.0 | The options argument (`resizeWidth`, `resizeHeight`, `imageOrientation`, `premultiplyAlpha` and the rest) is ignored. Scale with `drawImage` on an `OffscreenCanvas`. Images are decoded on the UI thread. A picked file and a `blob:` URL are read off it; a Blob in memory, an `ArrayBuffer` or an `<img>` is read on it too. |
| [`DOMMatrix`](web-platform/dom-matrix.md) | Partial | all | 0.2.0 | `new DOMMatrix("rotate(45deg)")` and `setMatrixValue()` throw a `TypeError`: CSS transform strings are not parsed. Pass 6 or 16 numbers, or chain `translate`, `rotate` and `scale`. |
| [`DOMPoint`](web-platform/dom-point.md) | Supported | all | 0.2.0 |  |
| [`WebGPU`](web-platform/webgpu.md) | Partial | all | 0.2.0 | On Vulkan, use `copyExternalImageToTexture` with a regular sampled texture. The Vulkan backend in wgpu 31 rejects external texture imports with `NotSupportedError`. Video imports and external copies support sRGB. The system player supplies no CORS metadata for remote HTTP media, so reading those video frames raises `SecurityError`. Local assets, data URLs and local media streams can supply frames. A worker has no `GPUCanvasContext`, `importExternalTexture()`, `GPUExternalTexture` or `VideoFrame`, and its `copyExternalImageToTexture()` takes an `ImageBitmap` or an `ImageData` only. On DirectX 12, a draw from `multiDrawIndirectCount()` gives `@builtin(vertex_index)` and `@builtin(instance_index)` without the draw's first vertex and first instance. Read the vertices from a vertex buffer, which does honour them. On DirectX 12, a mesh pipeline fails to compile when its task payload struct has a vector member: keep the payload to scalars. `@builtin(view_index)` reads 0 in the fragment stage of a mesh pipeline; read it in the mesh stage and pass it on as a `@per_primitive` value. On DirectX 12, a shader whose invocations may write the same texel of a storage texture taken from a binding array can fail to compile with error X3694: give each invocation its own texel. The acceleration structure API has no BLAS compaction, and wgpu's pipeline statistics queries (which wgpu 31 does not report on DirectX 12), ray tracing pipelines, ray hit vertex return and mesh shader points are not offered. |
| [`WebGL`](web-platform/webgl.md) | Deprecated | all |  | Use WebGPU. |
| [`WebGL 2`](web-platform/webgl-2.md) | Deprecated | all |  | Use WebGPU. |
| [`Web Audio`](web-platform/web-audio.md) | Partial | all | 0.2.0 | `OfflineAudioContext` renders in one piece: `suspend(time)` and `resume()` reject with `NotSupportedError`. Scheduled starts, stops and parameter changes land on the 128-frame block they fall in. It is an `instanceof AudioContext`. A `ConstantSourceNode` or any other node cannot be connected to an `AudioParam`. An `IIRFilterNode` filters at most 2 channels. A feedback loop needs a `DelayNode` in it, as in the spec, but the delay of a node in a loop is at least 1024 frames (about 21 ms at 48 kHz), not 128. Outside a loop any `delayTime` down to 0 is exact. `AudioParam` values are applied once per frame and smoothed, so `delayTime` glides to a new value and audio-rate modulation of a parameter is not possible. `DynamicsCompressorNode` follows the spec's parameters, look-ahead and make-up gain, but its knee and release curves are not Chromium's, so the same settings sound slightly different. A `PeriodicWave` keeps at most 1023 partials. `statechange` fires after the promise of `suspend()`, `resume()` or `close()` has resolved, and once after a context is made, which starts running. `fftSize` above 4096 throws a `TypeError`. `PannerNode` and `StereoPannerNode` accept up to two input channels. A larger `channelCount` throws `NotSupportedError`. On macOS, routing a media element through Web Audio requires file-based media, including files served over HTTP. AVFoundation audio mixes do not support HTTP Live Streaming (HLS) playlists. |
| [`AudioWorklet`](web-platform/audio-worklet.md) | Partial | all | 0.7.0 | A node has at most one input and one output. The input has two channels, the output two or one (`outputChannelCount`). A node's output reaches the graph at least 256 frames later than in a browser, and later still after its processor has fallen behind. A parameter has one value for each block: `parameters.name` always has length 1. Messages and `processorOptions` are copied and never transferred: numbers, strings, booleans, `null`, `undefined`, arrays, plain objects, `ArrayBuffer`s and typed arrays. Anything else throws `DataCloneError`. A processor's port has `postMessage` and `onmessage` only; the node's port is an `EventTarget` named `AudioWorkletPort`. A worklet file has no `fetch`, timers or `import()`. In an app built with `--aot` on Windows, the first module a context loads runs from a native image of its own; later modules of that context are interpreted. `OfflineAudioContext` has no worklet: `addModule()` rejects with `NotSupportedError`. |
| [`Spatial audio`](web-platform/spatial-audio.md) | Partial | Windows | 0.4.0 | Windows only, and only with a spatial sound format on for the device (Sound settings › Spatial sound). Without one, on macOS and Linux, and when the renderer fails, `'spatial'` panners render with HRTF and `spatialAudio.reason` says why; the reason is also logged once. The renderer has a limited number of objects (`spatialAudio.maxObjects`, often 15 to 32, shared with other apps; Skathi asks for at most 64). Panners past the limit, or whose object the renderer takes back, render with HRTF. An object leaves the graph at its panner. The `GainNode`s between the panner and the destination still scale it (the loudest path counts), and `suspend()` and a panner connected to no destination silence it, but other nodes after the panner (filters, analysers, stream destinations) do not see its sound. Put effects before the panner. A stereo input is mixed to mono for its object. Off with the `spatial-audio` Cargo feature off; `'spatial'` is then an invalid value and ignored. |
| [`getUserMedia`](web-platform/get-user-media.md) | Partial | all | 0.2.0 | No camera yet. |
| [`MediaDevices`](web-platform/media-devices.md) | Partial | all | 0.2.0 | No camera yet. |
| [`MediaStream`](web-platform/media-stream.md) | Partial | all | 0.2.0 | No camera yet. |
| [`<video>`](web-platform/video.md) | Partial | all | 0.2.0 | `drawImage(video)` on a canvas draws nothing yet. |
| [`<sk-surface>`](web-platform/sk-surface.md) | Partial | Windows, macOS, Linux | 0.4.0 | On Linux frames are CPU only: its GPU path (dmabuf) is not there yet, and `surfacedisplaychange` does not fire. Alpha is straight, not premultiplied. Frames are BGRA8, or half-float RGBA on a surface set to `Rgba16Float`: clipped at SDR white in a standard window, and up to the element's `dynamic-range-limit` in a window drawing HDR (Windows and macOS). |
| [`navigator.mediaSession`](web-platform/navigator-media-session.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`MediaMetadata`](web-platform/media-metadata.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`MediaRecorder`](web-platform/media-recorder.md) | Not planned | all |  |  |
| [`WebCodecs`](web-platform/webcodecs.md) | Partial | all | 0.9.0 |  |
| [`WebRTC`](web-platform/webrtc.md) | Not planned | all |  |  |

## System integration

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`navigator.language`](web-platform/navigator-language.md) | Supported | all | 0.2.0 |  |
| [`navigator.languages`](web-platform/navigator-languages.md) | Supported | all | 0.2.0 |  |
| [`navigator.maxTouchPoints`](web-platform/navigator-max-touch-points.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux under X11 it is `0`: the host does not deliver touch input there. |
| [`VirtualKeyboard API`](web-platform/virtual-keyboard.md) | Partial | Windows, Linux | 0.2.0 | Needs Windows 10 version 1803 or later, as in Chrome; on earlier versions the keyboard is not raised for you. Under Wayland, `boundingRect` stays all zeros and no `geometrychange` fires: no protocol tells an app where the on-screen keyboard is. With a version 1 compositor, `hide()` and `inputmode="none"` cannot put a keyboard away. Not tried with a compositor's keyboard yet; X11 has none of this. Only a keyboard docked at the bottom of the window is reported; a floating one covers nothing as far as the page is told, which is what Windows reports for it. The window does not shrink while the keyboard is up: a field nothing can scroll stays under it. Lay the page out from `boundingRect` with `overlaysContent` for that. `env(keyboard-inset-*)` is not supported. macOS has no touch keyboard: the object exists and does nothing. |
| [`navigator.userAgentData`](web-platform/navigator-user-agent-data.md) | Supported | all | 0.2.0 |  |
| [`navigator.permissions.query`](web-platform/navigator-permissions-query.md) | Supported | all | 0.2.0 |  |
| [`Async Clipboard`](web-platform/async-clipboard.md) | Partial | Windows, macOS, Linux | 0.2.0 | Windows and macOS write and read `ClipboardItem`s (`text/plain`, `text/html`, `image/png`). On Linux every `write()` rejects with `NotAllowedError` and `read()` returns only `text/plain`, while `writeText` and `readText` work. |
| [`PressureObserver`](web-platform/pressure-observer.md) | Partial | all | 0.7.0 | Observers run in the application window; a worker has no `PressureObserver`. Cross-origin permissions policies are outside this native window implementation. The only supported source is `cpu`. See [adaptive effects](guides/adaptive-effects.md) for the platform signals and examples. |
| [`navigator.getBattery`](web-platform/navigator-get-battery.md) | Supported | all | 0.2.0 |  |
| [`navigator.userActivation`](web-platform/navigator-user-activation.md) | Supported | all | 0.2.0 |  |
| [`navigator.windowControlsOverlay`](web-platform/navigator-window-controls-overlay.md) | Supported | all | 0.2.0 |  |
| [`launchQueue`](web-platform/launch-queue.md) | Supported | all | 0.2.0 |  |
| [`getScreenDetails`](web-platform/get-screen-details.md) | Supported | Windows, macOS, Linux | 0.11.0 | Linux: `label` is empty, `isInternal` is `false`, and `devicePixelRatio` is the main window's for every display. |
| [`navigator.setAppBadge`](web-platform/navigator-set-app-badge.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`navigator.clearAppBadge`](web-platform/navigator-clear-app-badge.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`navigator.wakeLock`](web-platform/navigator-wake-lock.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`navigator.share`](web-platform/navigator-share.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`navigator.canShare`](web-platform/navigator-can-share.md) | Supported | Windows, macOS | 0.2.0 |  |
| [`Passkeys`](web-platform/passkeys.md) | Supported | Windows, macOS | 0.2.0 | No conditional mediation (autofill). A web page's relying party ID defaults to its own domain. An app has no web origin, so it names the relying party itself: `rp.id` in `create()`, `rpId` in `get()`. On macOS the system serves a relying party only to an app associated with its domain: the app must be signed with a provisioning profile that grants the Associated Domains entitlement `webcredentials:<rpId>`, and `https://<rpId>/.well-known/apple-app-site-association` must list the app under `webcredentials`. On macOS, without that association, `create()` and `get()` reject with `NotAllowedError` and `isUserVerifyingPlatformAuthenticatorAvailable()` resolves `false`. On macOS the client data is the system's own, with the origin `https://<rpId>`. |
| [`Notification`](web-platform/notification.md) | Deprecated | all |  |  |
| [`Gamepad`](web-platform/gamepad.md) | Partial | all | 0.10.0 |  |
| [`Geolocation`](web-platform/geolocation.md) | Not planned | all |  |  |
| [`Vibration`](web-platform/vibration.md) | Not planned | all |  |  |
| [`Web Bluetooth`](web-platform/web-bluetooth.md) | Not planned | all |  |  |
| [`WebUSB`](web-platform/webusb.md) | Not planned | all |  |  |
| [`WebHID`](web-platform/webhid.md) | Not planned | all |  |  |
| [`Web Serial`](web-platform/web-serial.md) | Not planned | all |  |  |

## Native interfaces

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`DOMRectReadOnly`](web-platform/interface-dom-rect-read-only.md) | Declared in SDK |  |  |  |
| [`HTMLElement`](web-platform/interface-html-element.md) | Declared in SDK |  |  |  |
| [`SVGElement`](web-platform/interface-svg-element.md) | Declared in SDK |  |  |  |
| [`HTMLImageElement`](web-platform/interface-html-image-element.md) | Declared in SDK |  |  |  |
| [`GamepadEvent`](web-platform/interface-gamepad-event.md) | Declared in SDK |  |  |  |
| [`OfflineAudioContext`](web-platform/interface-offline-audio-context.md) | Declared in SDK |  |  |  |
| [`IDBKeyRange`](web-platform/interface-idb-key-range.md) | Declared in SDK |  |  |  |
| [`Clipboard`](web-platform/interface-clipboard.md) | Declared in SDK |  |  |  |
| [`FontFaceSetLoadEvent`](web-platform/interface-font-face-set-load-event.md) | Declared in SDK |  |  |  |
| [`DataTransferItem`](web-platform/interface-data-transfer-item.md) | Declared in SDK |  |  |  |
| [`DataTransferItemList`](web-platform/interface-data-transfer-item-list.md) | Declared in SDK |  |  |  |
| [`WorkerLocation`](web-platform/interface-worker-location.md) | Declared in SDK |  |  |  |
| [`PermissionStatus`](web-platform/interface-permission-status.md) | Declared in SDK |  |  |  |
| [`Permissions`](web-platform/interface-permissions.md) | Declared in SDK |  |  |  |
| [`IDBRequest`](web-platform/interface-idb-request.md) | Declared in SDK |  |  |  |
| [`IDBCursorWithValue`](web-platform/interface-idb-cursor-with-value.md) | Declared in SDK |  |  |  |
