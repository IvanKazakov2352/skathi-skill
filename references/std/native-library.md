# NativeLibrary

> A loaded library: its functions, where it was loaded from, and a way to stop calling it.

Source: https://skathi.land/std/native-library/

- Kind: Class (skathi:ffi)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/ffi.rs)

## Syntax

```ts
import { dlopen, type NativeLibrary } from "skathi:ffi";

readonly library.name: string
readonly library.path: string
readonly library.closed: boolean
readonly library.symbols: { [name]: NativeFunction | null }
library.close(): void

interface NativeFunction<S> {
  (...args): value            // typed from the signature
  readonly name: string
  readonly signature: S
}
```

## Behavior

- `dlopen()` makes it; there is nothing to construct.
- `symbols` is frozen. A function is `null` only for an `optional` entry whose symbol the library does not have.
- `path` is the file the library was loaded from, or its name for a `$SYSTEM` library.
- `close()` makes later calls throw `InvalidStateError`. The library stays loaded for as long as the app runs: unloading code that something may still point into is not safe, and a library is loaded once however often it is opened.
- Opening the same name twice gives two objects over one loaded library. Use that to declare one symbol with two signatures.

## Examples

### Check what a library has before using it

```ts
import { dlopen } from "skathi:ffi";

const codec = dlopen("codec", {
  codec_version: { returns: "u32" },
  codec_encode_fast: { args: ["buffer", "usize", "buffer"], returns: "i32", optional: true },
  codec_encode: { args: ["buffer", "usize", "buffer"], returns: "i32" },
});

const encode = codec.symbols.codec_encode_fast ?? codec.symbols.codec_encode;
console.log(codec.path, encode.name);
```

## Types

### SymbolsOf

```ts
export type SymbolsOf<S extends Record<string, Signature>> = {
    readonly [K in keyof S]: S[K]["optional"] extends true ? NativeFunction<S[K]> | null : NativeFunction<S[K]>;
};
```

## Related

- [dlopen()](dlopen.md)
- [FFIType](ffi-types.md)
