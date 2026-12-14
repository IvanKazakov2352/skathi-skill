# dlopen()

> Loads a library that sk.config.json allows and returns its C functions as JS functions.

Source: https://skathi.land/std/dlopen/

- Kind: Function (skathi:ffi)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. [Workers](../guides/workers.md)

## Syntax

```ts
import { dlopen } from "skathi:ffi";

dlopen<S extends Record<string, Signature>>(name: string, symbols: S): NativeLibrary<S>

interface Signature {
  args?: readonly FFIType[]   // default: none
  returns?: FFIType           // default: "void"
  errno?: boolean             // the call answers { value, errno }
  optional?: boolean          // a missing symbol is null instead of an error
  variadic?: number           // named parameters of a variadic function
  nonblocking?: boolean       // the call runs on a worker thread and answers with a promise
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | A name from `"permissions.ffi"` in sk.config.json. It is not a path: the config says where the library is. |
| `symbols` | `Record<string, Signature>` | The functions to look up, by their exported names, each with its argument and return [types](ffi-types.md). Write it as a literal so that TypeScript types every function from it. |

Returns: A [`NativeLibrary`](native-library.md) whose `symbols` has one function for each entry.

## Behavior

- A library loads only if sk.config.json lists it under [`"permissions.ffi"`](../sk-config.md#permissions). The rule is the same under `sk dev`. An app embedded in another program loads what that program allows with `Builder::allow_ffi()` instead, and the `ffi` feature of the `skathi` crate must be on.
- `"$APP/lib/sqlite3"` is a file in the app's folder; `sk build` copies it beside the executable at the same path; in a macOS bundle it goes under `Contents/Frameworks` and is signed with the identity of the app, so the hardened runtime loads it. `"$SYSTEM/user32"` is a library the system's loader finds in its own folders. Without an extension the host adds `.dll`, `.dylib` or `.so`, and outside Windows it also tries `lib<name>`.
- `sk check` compares the names with the config before the app runs: a `dlopen()` of a name that is not listed is the error SK6002, an import of `skathi:ffi` in an app that lists nothing is SK6001, a name that is not a literal is the warning SK6003, and a package in node_modules that imports `skathi:ffi` is the warning SK6005.
- Use it for a library you already have as a binary. For code you write yourself, a [native module](../embedding/native-modules.md) is the better path: it is typed from Rust, and a panic becomes a JS error instead of ending the app.
- A call is synchronous and runs on the JS thread: the window does not paint until it returns. For a function that takes long (a query, a decode, anything that waits), set `nonblocking: true`.
- A call with numbers, pointers or buffers costs 0.1 to 0.2 µs on a desktop CPU, a little more than any call into the host, and allocates nothing. A `cstring` or `wstring` argument is encoded and copied on every call, which costs several times more. A loop of millions of calls is better moved into the library.
- `nonblocking: true` runs the call on one of four worker threads and the function returns a promise. A wrong argument rejects the promise instead of throwing. A string is copied for the call. A `buffer` is copied too: the library works on the copy, and the bytes are written back into your buffer when the call returns, before the promise settles. Until then your buffer is unchanged, and what you write into it in the meantime is overwritten. A `pointer` is passed as it is: the memory must stay valid until the promise settles. A [`NativeBuffer`](native-buffer.md) is not copied: the library works on its memory, and its `buffer` is detached until the promise settles, as a transfer would detach it, so views made before the call read as empty. Its `buffer` is a new `ArrayBuffer` afterwards. Passing it to another call meanwhile throws `InvalidStateError`.
- Calls of one library may run at the same time on different threads, in any order. If the library is not safe for that, wait for one promise before you make the next call.
- A [`NativeCallback`](native-callback.md) that a nonblocking call invokes is called from another thread: it runs in the window or worker that made it, the next time that context takes its results (in a window, on the next frame), and only a `void` callback works.
- `errno: true` makes the call answer `{ value, errno }`. `errno` is the C `errno`, or `GetLastError()` on Windows, read on the same thread right after the call. It is whatever the last failing call left there: read it only when `value` says the call failed.
- `variadic` is for functions such as `printf`: list every argument of this call site in `args` and give the number of named parameters. Declaring a variadic function without it passes the arguments the wrong way on Windows and on Apple silicon.
- A struct is described with [`struct()`](ffi-struct.md). The type it gives goes in `args` or `returns` for a struct by value, and packs the bytes for a parameter that is a pointer to a struct.
- To hand the library a function of yours, make a [`NativeCallback`](native-callback.md) and pass its `pointer`.
- The call runs inside the app's process. A fault in the library (an access violation, a wrong signature) ends the app at once: no `pagehide`, no crash dialog, unsaved data is lost. The host prints `[crash] ffi: <library>!<symbol>` to stderr first.

## Examples

### Call a function of a system library

sk.config.json: "permissions": { "ffi": [{ "name": "user32", "path": "$SYSTEM/user32" }] }

```ts
import { dlopen } from "skathi:ffi";

const user32 = dlopen("user32", {
  MessageBoxW: { args: ["pointer", "wstring", "wstring", "u32"], returns: "i32" },
  GetSystemMetrics: { args: ["i32"], returns: "i32" },
});

const width = user32.symbols.GetSystemMetrics(0);
user32.symbols.MessageBoxW(null, `The screen is ${width} px wide`, "Skathi", 0);
```

### Ship a library with the app and read an error code

sk.config.json: "permissions": { "ffi": [{ "name": "sqlite3", "path": "$APP/lib/sqlite3" }] }

```ts
import { dlopen, NativePointer } from "skathi:ffi";

const sqlite = dlopen("sqlite3", {
  sqlite3_libversion: { returns: "cstring" },
  sqlite3_open: { args: ["cstring", "buffer"], returns: "i32" },
  sqlite3_close: { args: ["pointer"], returns: "i32" },
  sqlite3_errstr: { args: ["i32"], returns: "cstring" },
});

console.log(sqlite.symbols.sqlite3_libversion()); // "3.46.0"

const out = new BigUint64Array(1);
const code = sqlite.symbols.sqlite3_open("notes.db", out);
if (code !== 0) throw new Error(sqlite.symbols.sqlite3_errstr(code) ?? "sqlite3_open failed");
```

### A variadic function and an optional one

```ts
import { dlopen } from "skathi:ffi";
import { Encoding } from "skathi:encoding";

const crt = dlopen("crt", {
  snprintf: {
    args: ["buffer", "usize", "cstring", "i32", "f64"],
    returns: "i32",
    variadic: 3,
  },
  explicit_bzero: { args: ["buffer", "usize"], optional: true },
});

const line = new Uint8Array(64);
const length = crt.symbols.snprintf(line, line.length, "%d items, %.1f%%", 12, 99.5);
Encoding.decode(line.subarray(0, length), "utf-8"); // "12 items, 99.5%"

crt.symbols.explicit_bzero?.(line, line.length);
```

### A long call on a worker thread

```ts
import { dlopen } from "skathi:ffi";

const codec = dlopen("codec", {
  codec_decode: {
    args: ["buffer", "usize", "buffer", "usize"],
    returns: "i32",
    nonblocking: true,
  },
});

const pixels = new Uint8Array(width * height * 4);
// The window keeps painting; pixels is filled when the promise settles.
const code = await codec.symbols.codec_decode(file, file.length, pixels, pixels.length);
if (code !== 0) throw new Error(`codec_decode: ${code}`);
```

## Edge cases

- `NotAllowedError`: `name` is not in `"permissions.ffi"`, or the list is empty. The message has the entry to add.
- `NotFoundError`: the library, or a library it needs, could not be loaded, or it has no such symbol and the entry is not `optional`. The message has the system's own words.
- `NotSupportedError`: the host was built without the `ffi` feature. Hosts that `sk build` uses have it; an embedder turns it on.
- `TypeError`: a type that is not in the list, `"void"` as an argument, `"buffer"` as a return type, a struct by value in a variadic function.
- Calling a function with the wrong number of arguments, or with a value that is not of the declared type, throws a `TypeError` that names the function and the argument. An integer that does not fit throws a `RangeError`. Nothing is converted silently.
- A nonblocking call rejects with a `TypeError` for a `buffer` that is resizable or growable, since it could shrink before the bytes are written back. If its length changed anyway (the buffer was transferred), nothing is written back.
- `QuotaExceededError`: 256 nonblocking calls are already waiting or running.

## Related

- [FFIType](ffi-types.md)
- [struct()](ffi-struct.md)
- [NativeLibrary](native-library.md)
- [NativePointer](native-pointer.md)
- [NativeCallback](native-callback.md)
