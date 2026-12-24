# Task recipes · Skathi 0.15

## Rows jump or counters flicker

Use [motion](references/guides/motion.md). First verify that a reordered key identifies the same mounted item, not its index. Animate a move with layout-transition, an insertion with an entrance animation, a changing value with text-transition, and an interruptible transform with spring().

```css
.row { layout-transition: 400ms spring(0.2); }
.total { font-variant-numeric: tabular-nums; text-transition: numeric 300ms ease-out; }
```

Test reorder during an active transition, insertion, deletion and 99 → 100 → 99. With reduced motion CSS reaches final state immediately. Scripted element.animate() needs its own preference guard. For a scroll effect test forward and backward movement, the correct scroll container, and visibility with motion disabled.

## A menu drifts or renders off-screen

Read [anchor positioning](references/guides/anchor-positioning.md). Scope repeated trigger names to one row, anchor the menu to the matching button, and set fallback flips. Test first and last row, narrow window, scroll and resizing. Check whether a transform creates a containing block. If an OS popup must extend outside the window, consider [SkContextMenu](references/elements/sk-context-menu.md) instead. Verify Escape, focus return and keyboard navigation independently of placement.

## Streaming response fails after a successful request

Read [fetch](references/web-platform/fetch.md) and [Response](references/web-platform/response.md). Make one owner responsible for consuming the body. For JSON, keep both awaits inside the same error boundary; returning the pending promise from inside try without awaiting it misses later failures in that catch.

```ts
async function readJson(url: string, signal: AbortSignal) {
  try {
    const response = await fetch(url, { signal });
    if (!response.ok) throw new Error('HTTP ' + response.status);
    return await response.json();
  } catch (error) {
    if (signal.aborted) return undefined;
    throw error;
  }
}
```

For incremental text, handle a null body, pipe through TextDecoderStream and read to done. Cancel early on disposal, release the reader lock in finally and discard late updates from a superseded request. Test split UTF-8 characters, a truncated body and cancellation. A chunk is not a complete event or JSON record; buffer incomplete frames.

## Trace a wrong value in the running app

Check [debugger limits](references/devtools/debugger.md) first. Use a standard Windows or macOS development host, or a supported packaged build with devtools. No JS breakpoints on Linux or inside a custom executable, including sk dev --exe. A native image needs SK_APP_ENGINE=jit and a JIT-capable build. Plain sk dev does not supply custom host modules.

Example for a disposable local checkout fixture only. Replace the line and selector, set a bounded process timeout around wait, and avoid any real purchase or other external action.

```sh
bunx sk ctl debug break src/cart.ts:18
bunx sk ctl click .checkout
bunx sk ctl debug wait
bunx sk ctl debug stack
bunx sk ctl debug scopes
bunx sk ctl debug resume
```

Inspect only necessary values, resume the paused context even on failure, and clear test breakpoints in Sources. Do not paste raw scopes, logs or HAR data into the answer. Where stepping is unavailable, use a small fixture, explicit assertions and the available logs. A native crash is not a JS breakpoint problem.

## A published binary is smaller or crashes

[Configuration](references/sk-config.md): trim is experimental, publish-only, Windows x64 without publishDevtools. Compare --no-trim and --trim builds on the same target. Record what was removed and exercise dynamic and lazy uses of WebGPU, Web Audio and Lottie. If a feature disappears, keep it or disable trimming before shipping.

[Crash reports](references/guides/crash-reports.md): retain symbols per release, obtain consent for a report and keep it local. For the matching artifact use `bunx sk symbolicate crash-1.txt --symbols dist/release/.sk/symbols`. If symbols do not match, stop and request the correct build. The command is experimental. Do not upload reports automatically.

## Native viewport input or GPU recovery

Consult [GPU setup](references/embedding/gpu-setup.md), [surface input](references/embedding/surface-input.md) and [native frames](references/embedding/native-frames.md). Record the selected GPU and the presented frame associated with input. Test focus loss during a press, frame selection while moving, and swapping monitors. On device loss discard obsolete resources and rebuild only when DeviceReady arrives. If no target GPU is available, mark recovery untested.


## A utility compiles but has no effect

Verify the [Tailwind integration](references/quick-start.md) and `@import "tailwindcss";`. Check whether the class is emitted, then inspect the matched rule, layer order, selector and property value. Use [Issues](references/devtools/issues.md) for ignored declarations and [Components](references/devtools/components.md) for props and state. Isolate one class before rewriting the component. Check [nesting](references/css/feature-css-nesting.md), [registered properties](references/css/at-property.md) or [grid-lanes](references/css/display.md) as needed. Grid lanes are experimental. Test hover, keyboard focus, narrow width and contrast preferences.

## A form stopped saving

Read [form controls](references/elements/form-controls.md). Try empty, out-of-range and valid input. Expect no write on failure and exactly one on success. Clear a resolved custom error with `setCustomValidity("")`. Use [:user-invalid](references/css/pseudo-user-invalid.md) to avoid showing errors before interaction. For date, time, datetime-local, month and week, compare the canonical value with the localized display; do not silently reinterpret local time as UTC.

## Store notes without blocking a frame

[SQLite](references/std/sqlite.md): choose [Database](references/std/sqlite-database.md) for short synchronous work and [SQL](references/std/sqlite-sql.md) for background queries. Relative paths resolve in the app data directory. Bind values, never concatenate user input. For async work:

```ts
import { SQL } from "skathi:sqlite";
const sql = new SQL("notes.db");
try {
  const limit = 10;
  const rows = await sql`SELECT * FROM notes ORDER BY id DESC LIMIT ${limit}`;
  console.log(rows.length);
} finally {
  await sql.close();
}
```

Assumes an existing `notes` table with `id`. Test with a disposable DB, including an apostrophe in text, [transaction](references/std/sqlite-transaction.md) rollback after a failed second write and reopening the file. Map [errors](references/std/sqlite-errors.md) without logging private values. Do not test migrations against the only copy of user data.

## Keep a task or display awake

For background work, prefer the task overload of [power.keepAwake](references/std/power.md). For a visible presentation see [navigator.wakeLock](references/web-platform/navigator-wake-lock.md). Inspect `sk ctl power` before and after success, cancellation and failure; verify no extra hold survives. Check isolate permissions separately.

## Validate platform support

For [Web Crypto](references/web-platform/subtle-crypto.md), verify the exact operation, format, key usages and [CryptoKey](references/web-platform/crypto-key.md) restrictions. Keep sensitive data and key material out of logs. Do not invent a fallback for unsupported operations.

## Window tint, state and frame performance

For the whole finished window use [finalColor](references/guides/final-color.md) in `shaders/render.slang`, then [setFinalColorParams](references/window-api/set-final-color-params.md). Test neutral settings, alpha, text and two windows independently. Use a scoped effect for a single element. Check [window APIs](references/window-api.md) before selecting an app window or child window method. Verify minimize, maximize and restore against the matching events.

Use [Performance](references/devtools/performance.md) to compare the same scroll gesture and dataset. Do not treat release benchmarks as a promise. For [automation](references/devtools/scripting.md), read the initial state, click a visible enabled control and assert the resulting text or saved data. A covered target is a UI problem to investigate, not a reason to bypass interaction.

## A plugin that transforms a value

The API is experimental. Low shares the VM and thread. Moderate uses another VM and thread inside the process. Max uses a helper process. Decide which boundary is required **before** checking availability. A worker is for trusted work. Inspect actual time and memory enforcement; a soft limit is not a hard guarantee. Low is unavailable in a native image. Max requires a compatible host and helper routing; check Linux kernel requirements, macOS App Sandbox and C-interface restrictions in the [guide](references/guides/isolates.md).

Minimal capability probe using a fixed fixture, not user input:

```ts
import { isolator, IsolateLevel } from "skathi:isolator";

export async function probe() {
  const level = IsolateLevel.Max;
  const support = isolator.supports(level);
  if (!support.available) throw new Error(support.reason ?? "Process unavailable");
  const box = await isolator.create({
    level, limits: { memory: 32 * 1024 * 1024, taskTime: 250 }
  });
  try {
    box.define("example", "export function run(n) { return n + 1; }");
    const entry = await box.import("example");
    const result = await entry.call("run", 4);
    if (result !== 5) throw new Error("Unexpected plugin result");
  } finally {
    await box.terminate();
  }
}
```

Start with no grants. Validate inputs and outputs on the host. Expose a narrow operation instead of an entire service. Check [options](references/std/isolator-isolate-options.md), [limits](references/std/isolator-isolate-limits.md) and [exit information](references/std/isolator-isolate-exit.md). Test missing permissions, cancellation, exception cleanup and normal termination. Inspect a running app with `sk isolates`. For persistent sessions use a distinct partition per account, plan logout and deletion, and test that the other account is unaffected. Never use a real customer account as a denial-test fixture.

## Replace a numeric loop only when justified

Use [SIMD](references/std/simd.md) for whole batches. Check precision and output shape first. Reuse kernels outside hot loops. Compare map and reduction calls:

```ts
import { Simd } from "skathi:intrinsics";
const diff = Simd.kernelF32((a, b) => a.sub(b).abs());
const total = Simd.kernelF32((a, b) => a.sub(b).abs().sum());
const a = Float32Array.of(1, 3, 6), b = Float32Array.of(3, 6, 10);
const dst = new Float32Array(a.length);
diff.run(dst, a, b); // [2, 3, 4]
const score = total.run(a, b); // 9; no destination buffer
```

Check the element type, first input length, aliasing rules and scalar positions. Test small, odd and large sizes. Match float rounding and reduction order; `mulAddF32` and `fmaF32` can differ. Use [F64](references/std/simd-kernel-f64.md) for double precision or [I32](references/std/simd-kernel-i32.md) for signed integer work. Benchmark representative release builds, with JIT and AOT separately when supported. Do not promise acceleration from a microbenchmark.

## Host and release checks

For [managed hosting](references/embedding/dotnet.md), verify the target runtime, payload path relative to the installed program, module registration, generated declarations, cancellation and shutdown. Test one success and one rejected call from the UI. Distinguish .NET NativeAOT from [Skathi application AOT](references/guides/aot.md). A C host needs the matching shared library and C header from the release. Check ownership and callback lifetimes in that header. Do not assume Max is available through the C interface.

Use `sk payload info app.skpk` to inspect metadata and `sk payload view app.skpk` to inspect entries. Check the expected **application** version, not the SDK version. For custom hosts see [workload matching](references/embedding/shipping.md). Test startup outside the repository, missing resources, resize under load, keyboard focus and clean shutdown. For gesture changes also test touchpad input, size limits and a non-gesture alternative. Report explicitly which targets were not run.
