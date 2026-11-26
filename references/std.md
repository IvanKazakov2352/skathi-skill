# Skathi modules

> The modules every Skathi host provides under the skathi: prefix, each export with its own page: ending and restarting the app, its version, the Skathi it runs on, the operating system, the network, fixed-width numbers, TOML, binary data, encodings, C libraries, programs, native memory, images, strings, time, units and collections.

Source: https://skathi.land/std/

`skathi:*` is Skathi's own library: modules the host provides, imported by name the way Node has
`node:` modules. There is nothing to install. Every builder (`sk dev`, `sk build`, the Vite plugin)
resolves the prefix, and the types come with `@skathi-native/runtime`.

```ts
import { app } from "skathi:app";
import { os } from "skathi:os";
import { Runtime, runtime } from "skathi:runtime";
```

| Module                                     | What it gives                                                                         |
| ------------------------------------------ | ------------------------------------------------------------------------------------- |
| [`skathi:app`](#skathiapp)                 | `app.quit()`, `app.restart()`, `app.getVersion()`, and the `app*` objects             |
| [`skathi:runtime`](#skathiruntime)         | The Skathi version, the host's features, AOT and single-file                          |
| [`skathi:os`](#skathios)                   | Platform, architecture, OS release, host name, home and temp                          |
| [`skathi:network`](#skathinetwork)         | Online, internet reachability, connection type, metered and roaming                   |
| [`skathi:numeric`](#skathinumeric)         | Fixed-width integers and floats: `i8`…`u64`, `f16`, `f32`                             |
| [`skathi:toml`](#skathitoml)               | `TOML.parse()`, `TOML.stringify()`, and `import config from "./config.toml"`          |
| [`skathi:binary`](#skathibinary)           | Byte and bit readers and writers, byte order, LEB128, CRC-32 and CRC-64               |
| [`skathi:encoding`](#skathiencoding)       | Hex, Base32, Base64, legacy text encodings and MIME types                             |
| [`skathi:ffi`](#skathiffi)                 | `dlopen()`: C functions of the libraries the config allows, `struct()`, callbacks     |
| [`skathi:process`](#skathiprocess)         | `Process.spawn()`, `Process.exec()`: the programs the config allows, without a shell  |
| [`skathi:memory`](#skathimemory)           | `NativeBuffer`, `Arena`, `MemoryView`: native memory without a copy, freed on demand  |
| [`skathi:image`](#skathiimage)             | `ImageDecoder`, `ImageEncoder`, `Image`: image files decoded and encoded off-thread   |
| [`skathi:gpu`](#skathigpu)                 | `wgsl` types, `struct()`, `GpuTimer`, `readTexture()`, `readBuffer()` for WebGPU      |
| [`skathi:text`](#skathitext)               | `StringBuilder`, `StringReader`, `StringWriter`, `TextDiff`, `TextSearch`, `Glob`     |
| [`skathi:time`](#skathitime)               | `TimeSpan`, `Stopwatch`, `Deadline`, `Backoff`, `RetryPolicy`, `RateLimiter`, `Timer` |
| [`skathi:units`](#skathiunits)             | `DataSize`, `Frequency`, `Angle`                                                      |
| [`skathi:collections`](#skathicollections) | `BitSet`, `BloomFilter`, `RingBuffer`, `DisjointSet`, `Trie`, `IntervalTree`          |

A name Skathi has no module for is a build error that lists the ones there are. The modules are
part of the host, so they work the same under `sk dev` and in a built app. A module the embedding
program registers is a different thing: that is [`native:<name>`](embedding/native-modules.md).

Every export has its own page below: the signatures, what throws, examples and, where the
platforms differ, what each one does.

## Conventions

- **Errors.** A wrong argument throws a `TypeError`, a value out of range a `RangeError`, and text
  that does not parse a `SyntaxError`. Each page lists its own.
- **Classes are not globals.** `BitSet`, `TimeSpan` and the rest exist only as imports, so they
  never clash with a name in your code or in a library.
- **Bytes.** Where bytes are taken, any `ArrayBuffer`, typed array or `DataView` works, and in
  `skathi:binary`, `skathi:ffi` and `skathi:image` a [`NativeBuffer`](std/native-buffer.md) too.
- **Time.** Where a time is taken, it is milliseconds or a [`TimeSpan`](std/time-span.md).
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
| [`appLaunch`](app-api/app-launch.md) | Supported | all | 0.2.0 |  |
| [`appPermissions`](app-api/app-permissions.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`appShell`](app-api/app-shell.md) | Supported | all | 0.2.0; macOS 0.9.0 |  |
| [`appStorage`](app-api/app-storage.md) | Supported | all | 0.2.0 |  |
| [`appWindow`](window-api/app-window.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`appDevtools`](app-api/app-devtools.md) | Supported | all | 0.2.0 |  |
| [`appHost`](app-api/app-host.md) | Deprecated | all |  |  |
| [`appTray`](app-api/app-tray.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appHaptics`](app-api/app-haptics.md) | Partial | Windows, macOS | 0.6.0 |  |
| [`appFiles`](app-api/app-files.md) | Supported | all | 0.6.0 |  |
| [`appHotkeys`](app-api/app-hotkeys.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appLocale`](app-api/app-locale.md) | Supported | all | 0.2.0 |  |

## skathi:runtime

The Skathi the app runs on: its version, the features the host was built with, and whether the code was compiled ahead of time or packed into a single file.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`runtime`](std/runtime.md) | Supported | all | 0.7.0 |  |
| [`Runtime.isAot()`](std/runtime-is-aot.md) | Supported | all | 0.7.0 |  |
| [`Runtime.isSingleFile()`](std/runtime-is-single-file.md) | Supported | all | 0.7.0 |  |

## skathi:os

The machine: platform, architecture, OS release, host name, and the home and temp folders. Every value is read once and does not change while the app runs.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`os`](std/os.md) | Supported | all | 0.7.0 |  |

## skathi:network

Whether there is a connection, whether it reaches the internet, what kind it is, and whether it is metered or roaming, with an event when any of that changes.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`network`](std/network.md) | Partial | Windows, macOS, Linux | 0.7.0 | On macOS, `internet` reads `"none"` without a network and `"unknown"` with one: the system has no connectivity check to ask. `roaming` and `overDataLimit` read `null`. On Linux, `internet` and `metered` come from NetworkManager; on a system without it they read `"unknown"` and `null`. `roaming` and `overDataLimit` read `null`. Windows needs Windows 10 2004 or later. Before it `online` reads `true`, `internet` reads `"unknown"`, the three flags read `null` and no event fires. |
| [`Internet`](std/internet.md) | Partial | Windows, macOS, Linux | 0.7.0 | On macOS the value is `"none"` without a network and `"unknown"` with one: the system has no connectivity check to ask. On Linux without NetworkManager the value is `"unknown"`. On Windows before Windows 10 2004 the value is `"unknown"`. |
| [`ConnectionType`](std/connection-type.md) | Supported | all | 0.7.0 |  |

## skathi:numeric

Fixed-width integers and floats with the arithmetic of the width: wrapping, checked and saturating operations, bit operations and exact conversions.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`i8, i16, i32, u8, u16, u32`](std/integer-types.md) | Supported | all | 0.7.0 |  |
| [`i64, u64`](std/integer-types-64.md) | Supported | all | 0.7.0 |  |
| [`f16, f32`](std/float-types.md) | Supported | all | 0.7.0 |  |

## skathi:toml

TOML 1.1 to JS values and back, and `.toml` imports.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`TOML`](std/toml.md) | Supported | all | 0.7.0 |  |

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

## skathi:process

Programs started from JS without a shell: their output and input as streams, their exit code, and a run-to-the-end form that answers with the output as text. Only the programs sk.config.json lists under `permissions.process` start, with the arguments the list allows.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Process.spawn()`](std/process-spawn.md) | Supported | all | 0.7.0 |  |
| [`Process.exec()`](std/process-exec.md) | Supported | all | 0.7.0 |  |
| [`Process`](std/process.md) | Supported | all | 0.7.0 |  |

## skathi:memory

Native memory JS reads and writes without a copy and frees when it says so: buffers the host allocates, an arena that frees a frame's buffers at once, and strided views over them. FFI, `skathi:binary` and `skathi:gpu` take the buffers as they are.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`NativeBuffer`](std/native-buffer.md) | Supported | all | 0.7.0 |  |
| [`Arena`](std/arena.md) | Supported | all | 0.7.0 |  |
| [`MemoryView`](std/memory-view.md) | Supported | all | 0.7.0 |  |
| [`MemoryLayout`](std/memory-layout.md) | Supported | all | 0.7.0 |  |

## skathi:image

Image files decoded and encoded on worker threads, without a canvas: PNG, JPEG, WebP, GIF and BMP in, PNG, JPEG and WebP out, every frame of an animation, and decoded pixels in native memory that JS reads without a copy.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`Image`](std/image.md) | Supported | all | 0.7.0 |  |
| [`ImageDecoder`](std/image-decoder.md) | Supported | all | 0.7.0 |  |
| [`ImageEncoder`](std/image-encoder.md) | Supported | all | 0.7.0 |  |

## skathi:gpu

WGSL structs described once: the layout of a uniform, storage or vertex buffer, the declaration for the shader, and a writer that puts values at the right offsets; and two things every WebGPU app writes again, GPU pass timing and reading a texture or a buffer back. It goes with [WebGPU](web-platform/webgpu.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`wgsl`](std/wgsl.md) | Supported | all | 0.7.0 |  |
| [`struct()`](std/struct.md) | Supported | all | 0.7.0 |  |
| [`Struct`](std/struct-class.md) | Supported | all | 0.7.0 |  |
| [`StructWriter`](std/struct-writer.md) | Supported | all | 0.7.0 |  |
| [`GpuTimer`](std/gpu-timer.md) | Supported | all | 0.7.0 |  |
| [`readTexture()`](std/read-texture.md) | Supported | all | 0.7.0 |  |
| [`readBuffer()`](std/read-buffer.md) | Supported | all | 0.7.0 |  |

## skathi:text

Work on strings that is slow or long to write in JS: building text from many parts, reading it line by line, differences, three-way merges and git patches, a search for many words at once, and glob patterns.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`StringBuilder`](std/string-builder.md) | Supported | all | 0.7.0 |  |
| [`StringWriter`](std/string-writer.md) | Supported | all | 0.7.0 |  |
| [`StringReader`](std/string-reader.md) | Supported | all | 0.7.0 |  |
| [`TextDiff`](std/text-diff.md) | Supported | all | 0.7.0 |  |
| [`Patch`](std/patch.md) | Supported | all | 0.7.0 |  |
| [`TextSearch`](std/text-search.md) | Supported | all | 0.7.0 |  |
| [`Glob`](std/glob.md) | Supported | all | 0.7.0 |  |

## skathi:time

Durations as values, measuring elapsed time, deadlines that travel with a call, retry delays, rate limiting and a timer that does not drift.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`TimeSpan`](std/time-span.md) | Supported | all | 0.7.0 |  |
| [`Stopwatch`](std/stopwatch.md) | Supported | all | 0.7.0 |  |
| [`Deadline`](std/deadline.md) | Supported | all | 0.7.0 |  |
| [`Backoff`](std/backoff.md) | Supported | all | 0.7.0 |  |
| [`BackoffOptions`](std/backoff-options.md) | Supported | all | 0.7.0 |  |
| [`RetryPolicy`](std/retry-policy.md) | Supported | all | 0.7.0 |  |
| [`RateLimiter`](std/rate-limiter.md) | Supported | all | 0.7.0 |  |
| [`Timer`](std/timer.md) | Supported | all | 0.7.0 |  |

## skathi:units

Quantities that carry their unit: sizes of data, frequencies and angles, with parsing, conversion and formatting.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`DataSize`](std/data-size.md) | Supported | all | 0.7.0 |  |
| [`Frequency`](std/frequency.md) | Supported | all | 0.7.0 |  |
| [`Angle`](std/angle.md) | Supported | all | 0.7.0 |  |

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
