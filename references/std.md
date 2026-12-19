# Skathi modules

> Find a skathi: module by what you want to do, from reading a controller to decoding an image. Each module lists its public API with signatures and usage examples.

Source: https://skathi.land/std/


`skathi:*` is Skathi's own library: modules the host provides, imported by name the way Node has
`node:` modules. There is nothing to install. Every builder (`sk dev`, `sk build`, the Vite plugin)
resolves the prefix, and the types come with `@skathi-native/runtime`.

```ts
import { app } from "skathi:app";
import { os } from "skathi:os";
import { Database } from "skathi:sqlite";
import { Runtime, runtime } from "skathi:runtime";
```

| Module | What it gives | In a worker |
| --- | --- | --- |
| [`skathi:app`](#skathiapp) | `app.quit()`, `app.restart()`, `app.getVersion()`, and the `app*` objects | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |
| [`skathi:binary`](#skathibinary) | Byte and bit readers and writers, byte order, LEB128, CRC-32 and CRC-64 | A worker can import it. |
| [`skathi:collections`](#skathicollections) | `BitSet`, `BloomFilter`, `RingBuffer`, `DisjointSet`, `Trie`, `IntervalTree` | A worker can import it. |
| [`skathi:diagnostics`](#skathidiagnostics) | Error reporting without a vendor: a durable outbox, host events, the device context, sessions and debug IDs | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |
| [`skathi:encoding`](#skathiencoding) | Hex, Base32, Base64, legacy text encodings and MIME types | A worker can import it. |
| [`skathi:ffi`](#skathiffi) | `dlopen()` for C functions of the libraries the config allows, `struct()` and callbacks | A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. |
| [`skathi:fs`](#skathifs) | `fs`, `dirs` and `Path` for files and folders by path, in the app's folders and what the config allows | A worker can import it. There every call settles in the worker, the events of a watch and the chunks of a stream go to the worker that opened them, and the handles, streams and watches a worker opened close when it ends. |
| [`skathi:gamepad`](#skathigamepad) | `gamepads` for controller snapshots, button and axis events, and rumble | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |
| [`skathi:gpu`](#skathigpu) | `wgsl` types, `struct()`, `GpuTimer`, `readTexture()`, `readBuffer()` for WebGPU | A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. |
| [`skathi:hid`](#skathihid) | The USB HID devices the config allows: `hid.list()`, `connect` and `disconnect`, and `hid.open()` with input reports as events, output and feature reports | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |
| [`skathi:image`](#skathiimage) | `ImageDecoder`, `ImageEncoder`, `Image` for metadata, frame decoding and encoding off-thread | A worker can import it. There decoding and encoding run on the same task threads as on the page and settle in the worker. |
| [`skathi:intrinsics`](#skathiintrinsics) | CPU features and SIMD operations on typed arrays and native buffers | A worker can import it. |
| [`skathi:isolator`](#skathiisolator) | Runs plugin modules in a separate VM with explicit module and host-function grants. | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |
| [`skathi:memory`](#skathimemory) | `NativeBuffer`, `Arena`, `MemoryView` for native memory without a copy, freed on demand | A worker can import it. |
| [`skathi:network`](#skathinetwork) | Online, internet reachability, connection type, metered and roaming; `TcpSocket` to the hosts the config allows | A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. |
| [`skathi:numeric`](#skathinumeric) | Fixed-width integers and floats from `i8` to `u64`, plus `f16` and `f32` | A worker can import it. |
| [`skathi:os`](#skathios) | Platform, architecture, OS release, host name, home and temp | A worker can import it. |
| [`skathi:power`](#skathipower) | Keep the system or display awake while a task runs | A worker can import it. |
| [`skathi:process`](#skathiprocess) | `Process.spawn()` and `Process.exec()` for the programs the config allows, without a shell | A worker can import it. There the output, the exit and the stdin writes of a child reach the worker that started it, and its children are killed when the worker ends. |
| [`skathi:runtime`](#skathiruntime) | The Skathi version, the host's features, AOT and single-file, `gc` and `runtime.memoryUsage()` | A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. |
| [`skathi:serial`](#skathiserial) | The serial ports the config allows: `serial.list()`, `connect` and `disconnect`, and `serial.open()` with reads with timeouts, writes, streams, modem lines | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |
| [`skathi:sqlite`](#skathisqlite) | SQLite databases, prepared statements, transactions, encryption and backups | A worker can import it. Each worker opens its own connections. Terminating it interrupts a running query and rolls back unfinished transactions. |
| [`skathi:text`](#skathitext) | `StringBuilder`, `StringReader`, `StringWriter`, `TextDiff`, `TextSearch`, `FuzzyMatcher`, `Glob` | A worker can import it. |
| [`skathi:time`](#skathitime) | `TimeSpan`, `Stopwatch`, `Deadline`, `Backoff`, `RetryPolicy`, `RateLimiter`, `TaskQueue`, `Timer`, `sleep()` | A worker can import it. |
| [`skathi:toml`](#skathitoml) | `TOML.parse()`, `TOML.stringify()`, and `import config from "./config.toml"` | A worker can import it. |
| [`skathi:units`](#skathiunits) | `DataSize`, `Frequency`, `Angle` | A worker can import it. |
| [`skathi:usb`](#skathiusb) | The USB devices the config allows: `usb.list()`, `connect` and `disconnect`, and `usb.open()` with interface claims, control, bulk and interrupt transfers | Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. |

Use [`skathi:isolator`](guides/isolates.md) to run code apart from your app, in a realm, a VM or a process of its own, and grant it
individual modules or functions.

A name Skathi has no module for is a build error that lists the ones there are. The modules are
part of the host, so they work the same under `sk dev` and in a built app. A module the embedding
program registers is a different thing: that is [`native:<name>`](embedding/native-modules.md).

## Conventions

- **Errors.** A wrong argument throws a `TypeError`, a value out of range a `RangeError`, and text
  that does not parse a `SyntaxError`. Each page lists its own.
- **Classes are not globals.** `BitSet`, `TimeSpan` and the rest exist only as imports, so they
  never clash with a name in your code or in a library.
- **Bytes.** Where bytes are taken, any `ArrayBuffer`, typed array or `DataView` works, and in
  `skathi:binary`, `skathi:ffi` and `skathi:image` a [`NativeBuffer`](std/native-buffer.md) too.
- **Time.** Where a time is taken, it is milliseconds or a [`TimeSpan`](std/time-span.md).
- **Workers.** A [worker](guides/workers.md#skathi-modules-in-a-worker) imports the modules marked so
  in the table above. Importing another one in a worker file stops the build.
- **The `app*` objects.** `skathi:app` also exports `appTray`, `appShell`, `appWindow` and the rest.
  They have their own references: [App APIs](app-api.md) and the [Window API](window-api.md).

## skathi:app

Ending and restarting the app and reading its version, and the `app*` objects for the desktop around it: windows, tray, hotkeys, storage, the shell and the rest. Their rows open their pages in the [App API](app-api.md) and [Window API](window-api.md) references.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`app`](std/app.md) | Supported | all | 0.7.0 |  |
| [`app.quit()`](std/app-quit.md) | Supported | all | 0.7.0 |  |
| [`app.restart()`](std/app-restart.md) | Supported | all | 0.7.0 | In an app that runs inside another program, `restart()` throws an `Error` named `NotSupportedError`: the process is the embedder's. Ask the embedder to restart through a [native module](embedding/native-modules.md). |
| [`app.getVersion()`](std/app-get-version.md) | Supported | all | 0.7.0 |  |
| [`app.wheelScrollScale`](std/app-wheel-scroll-scale.md) | Supported | all | 0.7.0 |  |
| [`appCapture`](app-api/app-capture.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appDevtools`](app-api/app-devtools.md) | Supported | all | 0.2.0 |  |
| [`appFiles`](app-api/app-files.md) | Supported | all | 0.6.0 |  |
| [`appHaptics`](app-api/app-haptics.md) | Partial | Windows, macOS | 0.6.0 |  |
| [`appHost`](app-api/app-host.md) | Deprecated | all |  |  |
| [`appHotkeys`](app-api/app-hotkeys.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appLaunch`](app-api/app-launch.md) | Supported | all | 0.2.0 |  |
| [`appLocale`](app-api/app-locale.md) | Supported | all | 0.2.0 |  |
| [`appNotifications`](app-api/app-notifications.md) | Partial | Windows, macOS, Linux | 0.10.0 |  |
| [`appPermissions`](app-api/app-permissions.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`appShell`](app-api/app-shell.md) | Supported | all | 0.2.0; macOS 0.9.0 |  |
| [`appStorage`](app-api/app-storage.md) | Supported | all | 0.2.0 |  |
| [`appTray`](app-api/app-tray.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appWindow`](window-api/app-window.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`AppDesktopError`](std/app-app-desktop-error.md) | Declared in SDK |  |  |  |
| [`AppFiles`](std/app-app-files.md) | Declared in SDK |  |  |  |
| [`AppHaptics`](std/app-app-haptics.md) | Declared in SDK |  |  |  |
| [`AppHost`](std/app-app-host.md) | Declared in SDK |  |  |  |
| [`AppHostError`](std/app-app-host-error.md) | Declared in SDK |  |  |  |
| [`AppHotkeys`](std/app-app-hotkeys.md) | Declared in SDK |  |  |  |
| [`AppLocale`](std/app-app-locale.md) | Declared in SDK |  |  |  |
| [`AppNotifications`](std/app-app-notifications.md) | Declared in SDK |  |  |  |
| [`AppTray`](std/app-app-tray.md) | Declared in SDK |  |  |  |
| [`CapturePermission`](std/app-capture-permission.md) | Declared in SDK |  |  |  |
| [`CaptureSource`](std/app-capture-source.md) | Declared in SDK |  |  |  |
| [`DesktopNotificationOptions`](std/app-desktop-notification-options.md) | Declared in SDK |  |  |  |
| [`DevtoolsInfo`](std/app-devtools-info.md) | Declared in SDK |  |  |  |
| [`HapticOptions`](std/app-haptic-options.md) | Declared in SDK |  |  |  |
| [`HapticPattern`](std/app-haptic-pattern.md) | Declared in SDK |  |  |  |
| [`HapticTrigger`](std/app-haptic-trigger.md) | Declared in SDK |  |  |  |
| [`HotkeyBinding`](std/app-hotkey-binding.md) | Declared in SDK |  |  |  |
| [`HotkeyButton`](std/app-hotkey-button.md) | Declared in SDK |  |  |  |
| [`HotkeyChord`](std/app-hotkey-chord.md) | Declared in SDK |  |  |  |
| [`HotkeyEvent`](std/app-hotkey-event.md) | Declared in SDK |  |  |  |
| [`HotkeyStatus`](std/app-hotkey-status.md) | Declared in SDK |  |  |  |
| [`MessageArgs`](std/app-message-args.md) | Declared in SDK |  |  |  |
| [`Messages`](std/app-messages.md) | Declared in SDK |  |  |  |
| [`NotificationAction`](std/app-notification-action.md) | Declared in SDK |  |  |  |
| [`NotificationActivation`](std/app-notification-activation.md) | Declared in SDK |  |  |  |
| [`NotificationCapabilities`](std/app-notification-capabilities.md) | Declared in SDK |  |  |  |
| [`NotificationReceipt`](std/app-notification-receipt.md) | Declared in SDK |  |  |  |
| [`ScreenCaptureSource`](std/app-screen-capture-source.md) | Declared in SDK |  |  |  |
| [`SkLaunchEvent`](std/app-sk-launch-event.md) | Declared in SDK |  |  |  |
| [`TrayMenuEntry`](std/app-tray-menu-entry.md) | Declared in SDK |  |  |  |
| [`TrayMenuItem`](std/app-tray-menu-item.md) | Declared in SDK |  |  |  |
| [`TrayOptions`](std/app-tray-options.md) | Declared in SDK |  |  |  |
| [`TrayPixels`](std/app-tray-pixels.md) | Declared in SDK |  |  |  |

## skathi:binary

Reading and writing binary formats: byte and bit cursors over a buffer, byte order, LEB128 integers, and CRC-32 and CRC-64 checksums.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`BinaryReader`](std/binary-reader.md) | Supported | all | 0.7.0 |  |
| [`BinaryWriter`](std/binary-writer.md) | Supported | all | 0.7.0 |  |
| [`StructLayout`](std/struct-layout.md) | Supported | all | 0.7.0 |  |
| [`BitReader`](std/bit-reader.md) | Supported | all | 0.7.0 |  |
| [`BitWriter`](std/bit-writer.md) | Supported | all | 0.7.0 |  |
| [`Endian`](std/endian.md) | Supported | all | 0.7.0 |  |
| [`VarInt`](std/var-int.md) | Supported | all | 0.7.0 |  |
| [`CRC32`](std/crc32.md) | Supported | all | 0.7.0 |  |
| [`CRC64`](std/crc64.md) | Supported | all | 0.7.0 |  |

## skathi:collections

Data structures that JS does not have and that are slow to write in it: bit sets, Bloom filters, ring buffers, disjoint sets, tries and interval trees.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`BitSet`](std/bit-set.md) | Supported | all | 0.7.0 |  |
| [`BloomFilter`](std/bloom-filter.md) | Supported | all | 0.7.0 |  |
| [`RingBuffer`](std/ring-buffer.md) | Supported | all | 0.7.0 | `Deque`, `PriorityQueue`, the sorted and ordered maps, `LRUCache` and the other containers of arbitrary values are not in this module yet. |
| [`DisjointSet`](std/disjoint-set.md) | Supported | all | 0.7.0 |  |
| [`Trie`](std/trie.md) | Supported | all | 0.7.0 | `Deque`, `PriorityQueue`, the sorted and ordered maps, `LRUCache` and the other containers of arbitrary values are not in this module yet. |
| [`IntervalTree`](std/interval-tree.md) | Supported | all | 0.7.0 | `Deque`, `PriorityQueue`, the sorted and ordered maps, `LRUCache` and the other containers of arbitrary values are not in this module yet. |

## skathi:diagnostics

What an error reporter needs from the host, with no vendor in it: an outbox on disk that sends from a host thread and survives going offline and closing, events for console lines, requests, windows and the outbox's answers, the device and app context, how the last launch ended, and the debug IDs that match stack frames to the source maps `sk publish` writes. [`@skathi-native/sentry`](guides/sentry.md) is built on it.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`diagnostics`](std/diagnostics.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.outbox.enqueue()`](std/diagnostics-outbox-enqueue.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.outbox.hold()`](std/diagnostics-outbox-hold.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.outbox.flush()`](std/diagnostics-outbox-flush.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.onHostEvent()`](std/diagnostics-on-host-event.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.context()`](std/diagnostics-context.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.session()`](std/diagnostics-session.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.updateSession()`](std/diagnostics-update-session.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.setConsent()`](std/diagnostics-set-consent.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.debugIds()`](std/diagnostics-debug-ids.md) | Supported | all | 0.12.0 |  |
| [`diagnostics.sourceSections()`](std/diagnostics-source-sections.md) | Supported | all | 0.12.0 |  |

## skathi:encoding

Bytes to text and back: hex, Base32, Base64, the legacy text encodings `TextDecoder` knows and can also encode here, and MIME types by extension or content.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Hex`](std/hex.md) | Supported | all | 0.7.0 |  |
| [`Base16`](std/base16.md) | Supported | all | 0.7.0 |  |
| [`Base32`](std/base32.md) | Supported | all | 0.7.0 |  |
| [`Base64`](std/base64.md) | Supported | all | 0.7.0 |  |
| [`Mime`](std/mime.md) | Supported | all | 0.7.0 |  |
| [`Encoding`](std/encoding.md) | Supported | all | 0.7.0 |  |

## skathi:ffi

C functions of a library the app ships or the system has, called from JS without a Rust build. Only the libraries sk.config.json lists under `permissions.ffi` load. A fault in the library ends the app; for your own native code, write a [native module](embedding/native-modules.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`dlopen()`](std/dlopen.md) | Supported | all | 0.7.0 |  |
| [`FFIType`](std/ffi-types.md) | Supported | all | 0.7.0 |  |
| [`struct()`](std/ffi-struct.md) | Supported | all | 0.7.0 |  |
| [`NativeLibrary`](std/native-library.md) | Supported | all | 0.7.0 |  |
| [`NativePointer`](std/native-pointer.md) | Supported | all | 0.7.0 |  |
| [`NativeCallback`](std/native-callback.md) | Supported | all | 0.7.0 |  |
| [`FieldType`](std/ffi-field-type.md) | Declared in SDK |  |  |  |

## skathi:fs

Files and folders by path, on worker threads: read and write whole files, list, copy, move and remove, the app's own folders, and path strings by the platform's rules. The app's folders need no permission; any other path must be under an entry of `permissions.fs`.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`fs`](std/fs.md) | Supported | all | 0.7.0 |  |
| [`fs.write()`](std/fs-write.md) | Supported | all | 0.7.0 |  |
| [`fs.readable()`](std/fs-readable.md) | Supported | all | 0.7.0 |  |
| [`fs.writable()`](std/fs-writable.md) | Supported | all | 0.7.0 |  |
| [`fs.file()`](std/fs-file.md) | Supported | all | 0.7.0 |  |
| [`fs.open()`](std/fs-open.md) | Supported | all | 0.7.0 |  |
| [`fs.walk()`](std/fs-walk.md) | Supported | all | 0.7.0 |  |
| [`fs.watch()`](std/fs-watch.md) | Supported | all | 0.7.0 |  |
| [`dirs`](std/fs-dirs.md) | Supported | all | 0.7.0 |  |
| [`Path`](std/fs-path.md) | Supported | all | 0.7.0 |  |
| [`EntryKind`](std/fs-entry-kind.md) | Declared in SDK |  |  |  |

## skathi:gamepad

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`gamepads`](std/gamepads.md) | Supported | all | 0.10.0 |  |
| [`ControllerAxis`](std/gamepad-controller-axis.md) | Declared in SDK |  |  |  |
| [`ControllerButton`](std/gamepad-controller-button.md) | Declared in SDK |  |  |  |
| [`ControllerFamily`](std/gamepad-controller-family.md) | Declared in SDK |  |  |  |

## skathi:gpu

WGSL structs described once: the layout of a uniform, storage or vertex buffer, the declaration for the shader, and a writer that puts values at the right offsets; and two things every WebGPU app writes again, GPU pass timing and reading a texture or a buffer back. It goes with [WebGPU](web-platform/webgpu.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`wgsl`](std/wgsl.md) | Supported | all | 0.7.0 |  |
| [`struct()`](std/struct.md) | Supported | all | 0.7.0 |  |
| [`Struct`](std/struct-class.md) | Supported | all | 0.7.0 |  |
| [`StructWriter`](std/struct-writer.md) | Supported | all | 0.7.0 |  |
| [`loadShader()`](std/load-shader.md) | Supported | all | 0.7.0 |  |
| [`GpuTimer`](std/gpu-timer.md) | Supported | all | 0.7.0 |  |
| [`readTexture()`](std/read-texture.md) | Supported | all | 0.7.0 |  |
| [`readBuffer()`](std/read-buffer.md) | Supported | all | 0.7.0 |  |
| [`ComputeKernelInfo`](std/gpu-compute-kernel-info.md) | Declared in SDK |  |  |  |
| [`FullscreenPassInfo`](std/gpu-fullscreen-pass-info.md) | Declared in SDK |  |  |  |
| [`LoadedComputeKernel`](std/gpu-loaded-compute-kernel.md) | Declared in SDK |  |  |  |
| [`LoadedFullscreenPass`](std/gpu-loaded-fullscreen-pass.md) | Declared in SDK |  |  |  |
| [`PassStage`](std/gpu-pass-stage.md) | Declared in SDK |  |  |  |
| [`ShaderStage`](std/gpu-shader-stage.md) | Declared in SDK |  |  |  |
| [`VectorLike`](std/gpu-vector-like.md) | Declared in SDK |  |  |  |

## skathi:hid

USB HID devices that are not keyboards or mice: input reports as events, output and feature reports with timeouts, the devices there are, and events as they come and go. Only the devices sk.config.json allows under `permissions.hid` are shown or open, and only the collections its rules name; security keys, keyboards, pointers and touch screens never are.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`hid.open()`](std/hid-open.md) | Supported | all | 0.11.0 |  |
| [`hid.list()`](std/hid-list.md) | Supported | all | 0.11.0 |  |
| [`hid.onconnect`](std/hid-events.md) | Supported | all | 0.11.0 |  |
| [`HidDeviceInfo`](std/hid-device-info.md) | Supported | all | 0.11.0 |  |
| [`HidDevice`](std/hid-device.md) | Supported | all | 0.11.0 | On Windows each top-level collection of an interface is a device of its own; they are put back together here, so one `HidDevice` is one interface. The system keeps keyboards and mice for itself and opens them to no program. It does not keep the report descriptor: `getReportDescriptor()` rejects with `ENOTSUP`. On Windows a report is as long as the end of its last field: the system does not keep constant padding after it, so a report whose descriptor ends in padding comes that many bytes shorter than on Linux and macOS, and takes that many fewer. On a system that keeps its parsed descriptors in a form this module does not know, every report of a kind is as long as the collection's longest one. |
| [`HidError`](std/hid-hid-error.md) | Declared in SDK |  |  |  |

## skathi:image

Read image dimensions and orientation, decode still images and animated frames, and encode images on worker threads. JS can read the decoded pixels directly in native memory.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Image`](std/image.md) | Supported | all | 0.7.0 |  |
| [`ImageDecoder`](std/image-decoder.md) | Supported | all | 0.7.0 |  |
| [`ImageEncoder`](std/image-encoder.md) | Supported | all | 0.7.0 |  |
| [`ImageType`](std/image-image-type.md) | Declared in SDK |  |  |  |

## skathi:intrinsics

Apply a single operation to a typed array or native buffer, or combine operations in a reusable [F32](std/simd-kernel-f32.md), [F64](std/simd-kernel-f64.md) or [I32](std/simd-kernel-i32.md) kernel. [Simd](std/simd.md) chooses the implementation for the processor. You can also check [CPU features](std/cpu.md) and select an instruction set yourself. The [SIMD guide](guides/simd.md) shows when a batch beats a JavaScript loop.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Simd`](std/simd.md) | Supported | all | 0.13.0 |  |
| [`F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer`](std/simd-buffers.md) | Supported | all | 0.13.0 |  |
| [`Simd.kernelF32()`](std/simd-kernel-f32.md) | Supported | all | 0.13.0 |  |
| [`Simd.kernelF64()`](std/simd-kernel-f64.md) | Supported | all | 0.13.0 |  |
| [`Simd.kernelI32()`](std/simd-kernel-i32.md) | Supported | all | 0.13.0 |  |
| [`Simd reductions for F32 and F64`](std/simd-reductions.md) | Supported | all | 0.13.0 |  |
| [`Cpu`](std/cpu.md) | Supported | all | 0.13.0 |  |
| [`Instruction sets`](std/instruction-sets.md) | Supported | all | 0.13.0 |  |

## skathi:isolator

Experimental. Run code apart from the app, in a realm, a VM or a process of its own, with only the access you grant. See [Isolates](guides/isolates.md) for levels, grants, messages and limits.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`isolator`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`IsolateLevel`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`Isolate`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`IsolateModule`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`IsolateError`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`StorageGrant`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`NetGrant`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`IsolatePartition`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`IsolateLocal`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`SharedPool`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`Slot`](guides/isolates.md) | Supported | all | 0.13.0 |  |
| [`FsGrant`](std/isolator-fs-grant.md) | Declared in SDK |  |  |  |
| [`GrantedPool`](std/isolator-granted-pool.md) | Declared in SDK |  |  |  |
| [`HostFunction`](std/isolator-host-function.md) | Declared in SDK |  |  |  |
| [`IsolateCookie`](std/isolator-isolate-cookie.md) | Declared in SDK |  |  |  |
| [`IsolateCookieInit`](std/isolator-isolate-cookie-init.md) | Declared in SDK |  |  |  |
| [`IsolateCookies`](std/isolator-isolate-cookies.md) | Declared in SDK |  |  |  |
| [`IsolateExit`](std/isolator-isolate-exit.md) | Declared in SDK |  |  |  |
| [`IsolateLimits`](std/isolator-isolate-limits.md) | Declared in SDK |  |  |  |
| [`IsolateMemory`](std/isolator-isolate-memory.md) | Declared in SDK |  |  |  |
| [`IsolateNetworkEvent`](std/isolator-isolate-network-event.md) | Declared in SDK |  |  |  |
| [`IsolateOptions`](std/isolator-isolate-options.md) | Declared in SDK |  |  |  |
| [`IsolateSupport`](std/isolator-isolate-support.md) | Declared in SDK |  |  |  |
| [`ModuleSource`](std/isolator-module-source.md) | Declared in SDK |  |  |  |
| [`PartitionKind`](std/isolator-partition-kind.md) | Declared in SDK |  |  |  |
| [`PartitionUsage`](std/isolator-partition-usage.md) | Declared in SDK |  |  |  |
| [`QuotaGrant`](std/isolator-quota-grant.md) | Declared in SDK |  |  |  |
| [`SharedPoolOptions`](std/isolator-shared-pool-options.md) | Declared in SDK |  |  |  |
| [`SlotWaitOptions`](std/isolator-slot-wait-options.md) | Declared in SDK |  |  |  |

## skathi:memory

Native memory JS reads and writes without a copy and frees when it says so: buffers the host allocates, an arena that frees a frame's buffers at once, and strided views over them. FFI, `skathi:binary` and `skathi:gpu` take the buffers as they are.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`NativeBuffer`](std/native-buffer.md) | Supported | all | 0.7.0 |  |
| [`Arena`](std/arena.md) | Supported | all | 0.7.0 |  |
| [`MemoryView`](std/memory-view.md) | Supported | all | 0.7.0 |  |
| [`MemoryLayout`](std/memory-layout.md) | Supported | all | 0.7.0 |  |

## skathi:network

Whether there is a connection, whether it reaches the internet, what kind it is, and whether it is metered or roaming, with an event when any of that changes. TCP connections as web streams, to the hosts and ports sk.config.json allows under `permissions.network`.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`certificatePins`](std/certificate-pins.md) | Supported | all | 0.13.0 | Pins apply to `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, the diagnostics sender and network image loads through `<img>` and CSS `url()`. Only `fetch` and `WebSocket` can trigger a diagnostic handshake. For `skathi:image`, fetch the bytes first. Direct `<video>` and `<audio>` URLs go to Media Foundation on Windows, AVFoundation on macOS and GStreamer on Linux. Those players and embedded WebViews use their own trust settings. `TcpSocket` has no TLS support. |
| [`network`](std/network.md) | Partial | Windows, macOS, Linux | 0.7.0 | On macOS, `internet` reads `"none"` without a network and `"unknown"` with one: the system has no connectivity check to ask. `roaming` and `overDataLimit` read `null`. On Linux, `internet` and `metered` come from NetworkManager; on a system without it they read `"unknown"` and `null`. `roaming` and `overDataLimit` read `null`. Windows needs Windows 10 2004 or later. Before it `online` reads `true`, `internet` reads `"unknown"`, the three flags read `null` and no event fires. |
| [`Internet`](std/internet.md) | Partial | Windows, macOS, Linux | 0.7.0 | On macOS the value is `"none"` without a network and `"unknown"` with one: the system has no connectivity check to ask. On Linux without NetworkManager the value is `"unknown"`. On Windows before Windows 10 2004 the value is `"unknown"`. |
| [`ConnectionType`](std/connection-type.md) | Supported | all | 0.7.0 |  |
| [`TcpSocket.connect()`](std/tcp-socket-connect.md) | Supported | all | 0.11.0 |  |
| [`TcpSocket`](std/tcp-socket.md) | Supported | all | 0.11.0 |  |
| [`SocketAddress`](std/socket-address.md) | Supported | all | 0.11.0 |  |
| [`SocketError`](std/socket-error.md) | Supported | all | 0.11.0 |  |
| [`TlsOptions`](std/tls-options.md) | Supported | all | 0.11.0 |  |

## skathi:numeric

Fixed-width integers and floats with the arithmetic of the width: wrapping, checked and saturating operations, bit operations and exact conversions.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`i8, i16, i32, u8, u16, u32`](std/integer-types.md) | Supported | all | 0.7.0 |  |
| [`i64, u64`](std/integer-types-64.md) | Supported | all | 0.7.0 |  |
| [`f16, f32`](std/float-types.md) | Supported | all | 0.7.0 |  |

## skathi:os

The machine: platform, architecture, OS release, host name, and the home and temp folders. Every value is read once and does not change while the app runs.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`os`](std/os.md) | Supported | all | 0.7.0 |  |

## skathi:power

Prevent idle sleep during work that can continue with the window hidden.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`power`](std/power.md) | Supported | all | 0.14.0 |  |

## skathi:process

Programs started from JS without a shell: their output and input as streams, their exit code, and a run-to-the-end form that answers with the output as text. Only the programs sk.config.json lists under `permissions.process` start, with the arguments the list allows.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Process.spawn()`](std/process-spawn.md) | Supported | all | 0.7.0 |  |
| [`Process.exec()`](std/process-exec.md) | Supported | all | 0.7.0 |  |
| [`Process`](std/process.md) | Supported | all | 0.7.0 |  |

## skathi:runtime

The Skathi the app runs on: its version, the features the host was built with, and whether the code was compiled ahead of time or packed into a single file. The JS heap: its size, collections on demand, and an event when the system runs low on memory.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`runtime`](std/runtime.md) | Supported | all | 0.7.0 |  |
| [`Runtime.isAot()`](std/runtime-is-aot.md) | Supported | all | 0.7.0 |  |
| [`Runtime.isSingleFile()`](std/runtime-is-single-file.md) | Supported | all | 0.7.0 |  |
| [`runtime.memoryUsage()`](std/runtime-memory-usage.md) | Supported | all | 0.11.0 |  |
| [`gc`](std/gc.md) | Supported | all | 0.11.0 |  |
| [`gc.collect()`](std/gc-collect.md) | Supported | all | 0.11.0 |  |
| [`gc.stats()`](std/gc-stats.md) | Supported | all | 0.11.0 |  |

## skathi:serial

Serial ports opened for this app alone: speed and framing, reads with a timeout, a pause that ends a frame or an exact length, writes with a timeout, web streams, and the modem lines. The ports there are, and events as they come and go. Only the ports sk.config.json allows under `permissions.serial`, by name or by USB device, are shown or open, and only ports with a device behind them.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`serial.open()`](std/serial-open.md) | Supported | all | 0.11.0 |  |
| [`serial.list()`](std/serial-list.md) | Supported | all | 0.11.0 |  |
| [`serial.onconnect`](std/serial-events.md) | Supported | all | 0.11.0 |  |
| [`SerialPortInfo`](std/serial-port-info.md) | Supported | all | 0.11.0 | On Windows `manufacturer` is left out: the system keeps the driver's maker, not the device's. On Windows `product` is the name the device reports for the port, which for a device with several ports may be its interface's rather than its own. |
| [`SerialPort`](std/serial-port.md) | Supported | all | 0.11.0 |  |
| [`port.read()`](std/serial-port-read.md) | Supported | all | 0.11.0 |  |
| [`FlowControl`](std/serial-flow-control.md) | Declared in SDK |  |  |  |
| [`Parity`](std/serial-parity.md) | Declared in SDK |  |  |  |
| [`Rs485Options`](std/serial-rs485-options.md) | Declared in SDK |  |  |  |
| [`SerialError`](std/serial-serial-error.md) | Declared in SDK |  |  |  |

## skathi:sqlite

SQLite files and memory databases with prepared statements, transactions, user-defined functions, encrypted storage and online backups.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`skathi:sqlite`](std/sqlite.md) | Supported | all | 0.14.0 |  |
| [`Database`](std/sqlite-database.md) | Supported | all | 0.14.0 |  |
| [`Statement`](std/sqlite-statement.md) | Supported | all | 0.14.0 |  |
| [`Database.transaction`](std/sqlite-transaction.md) | Supported | all | 0.14.0 |  |
| [`Database.function`](std/sqlite-functions.md) | Supported | all | 0.14.0 |  |
| [`SQL`](std/sqlite-sql.md) | Supported | all | 0.14.0 |  |
| [`SQLiteError`](std/sqlite-errors.md) | Supported | all | 0.14.0 |  |

## skathi:text

Build and read strings, compute differences and three-way merges, apply git patches, search for many words at once, rank labels with fuzzy matching, and match paths with globs.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`StringBuilder`](std/string-builder.md) | Supported | all | 0.7.0 |  |
| [`StringWriter`](std/string-writer.md) | Supported | all | 0.7.0 |  |
| [`StringReader`](std/string-reader.md) | Supported | all | 0.7.0 |  |
| [`TextDiff`](std/text-diff.md) | Supported | all | 0.7.0 |  |
| [`Patch`](std/patch.md) | Supported | all | 0.7.0 |  |
| [`TextSearch`](std/text-search.md) | Supported | all | 0.7.0 |  |
| [`FuzzyMatcher`](std/fuzzy-matcher.md) | Supported | all | 0.10.0 |  |
| [`Glob`](std/glob.md) | Supported | all | 0.7.0 |  |
| [`MergeConflict`](std/text-merge-conflict.md) | Declared in SDK |  |  |  |

## skathi:time

Durations as values, measuring elapsed time, a pause that can be cancelled, deadlines that travel with a call, retry delays, rate limiting, bounded task queues and a timer that does not drift.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`TimeSpan`](std/time-span.md) | Supported | all | 0.7.0 |  |
| [`Stopwatch`](std/stopwatch.md) | Supported | all | 0.7.0 |  |
| [`Deadline`](std/deadline.md) | Supported | all | 0.7.0 |  |
| [`Backoff`](std/backoff.md) | Supported | all | 0.7.0 |  |
| [`BackoffOptions`](std/backoff-options.md) | Supported | all | 0.7.0 |  |
| [`RetryPolicy`](std/retry-policy.md) | Supported | all | 0.7.0 |  |
| [`RateLimiter`](std/rate-limiter.md) | Supported | all | 0.7.0 |  |
| [`TaskQueue`](std/task-queue.md) | Supported | all | 0.10.0 |  |
| [`Timer`](std/timer.md) | Supported | all | 0.7.0 |  |
| [`sleep()`](std/sleep.md) | Supported | all | 0.11.0 |  |

## skathi:toml

TOML 1.1 to JS values and back, and `.toml` imports.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`TOML`](std/toml.md) | Supported | all | 0.7.0 |  |

## skathi:units

Quantities that carry their unit: sizes of data, frequencies and angles, with parsing, conversion and formatting.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`DataSize`](std/data-size.md) | Supported | all | 0.7.0 |  |
| [`Frequency`](std/frequency.md) | Supported | all | 0.7.0 |  |
| [`Angle`](std/angle.md) | Supported | all | 0.7.0 |  |

## skathi:usb

USB devices with no driver of their own, as a board running your firmware is: claim an interface, then control, bulk and interrupt transfers with timeouts and an `AbortSignal`, the devices there are, and events as they come and go. Only the devices sk.config.json allows under `permissions.usb` are shown or open; interfaces of classes with a module or permission of their own (cdc, hid, mass storage and the rest) stay closed unless a rule names the class, and hubs and security keys never open.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`usb.open()`](std/usb-open.md) | Supported | all | 0.11.0 |  |
| [`usb.list()`](std/usb-list.md) | Supported | all | 0.11.0 |  |
| [`usb.onconnect`](std/usb-events.md) | Supported | all | 0.11.0 |  |
| [`UsbDeviceInfo`](std/usb-device-info.md) | Supported | all | 0.11.0 |  |
| [`UsbDevice`](std/usb-device.md) | Supported | all | 0.11.0 | On Windows an interface can be claimed only while WinUSB is its driver; any other driver rejects with `ENOTSUP`, and `UsbInterfaceInfo.driver` says which one it has. A device of your own gets WinUSB without an installer when its firmware answers the Microsoft OS 2.0 descriptors with the compatible id `WINUSB`; TinyUSB, the ESP-IDF and Zephyr can do that. For a device whose firmware you cannot change, Zadig installs WinUSB for one interface. `reset()` rejects with `ENOTSUP`, as WinUSB has no reset of the whole device. On macOS an interface a driver of the system holds cannot be taken, and `detachKernelDriver` does nothing: claim rejects with `EBUSY`. Interfaces with no driver, as a vendor interface has, are claimed as they are. Isochronous endpoints are listed but take no transfers, and the configuration cannot be changed: the device stays in the one the system chose. |
| [`UsbAlternateInterface`](std/usb-usb-alternate-interface.md) | Declared in SDK |  |  |  |
| [`UsbEndpoint`](std/usb-usb-endpoint.md) | Declared in SDK |  |  |  |
| [`UsbError`](std/usb-usb-error.md) | Declared in SDK |  |  |  |
