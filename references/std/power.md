# power

> Keep the system awake while a task runs, then release the hold before the caller gets the result or error.

Source: https://skathi.land/std/power/

- Kind: Object (skathi:power)
- Status in Skathi: Supported since 0.14.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.14: Arrived in 0.14.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/power.rs)

## Syntax

```ts
import { power, type Power, type AwakeOptions, type AwakeLevel, type AwakeHold, type AwakeReleaseEvent, type AwakeReleaseCause } from "skathi:power";

/** Resolves when the system accepts the request. Release the hold when work ends.
Releases before the task's result reaches the caller. A refused request still runs the task. */
power.keepAwake(options: AwakeOptions): Promise<AwakeHold>
power.keepAwake<T>(options: AwakeOptions, task: (hold: AwakeHold) => T | PromiseLike<T>): Promise<T>

export interface Power {
    /** Resolves when the system accepts the request. Release the hold when work ends. */
    keepAwake(options: AwakeOptions): Promise<AwakeHold>;
    /** Releases before the task's result reaches the caller. A refused request still runs the task. */
    keepAwake<T>(options: AwakeOptions, task: (hold: AwakeHold) => T | PromiseLike<T>): Promise<T>;
}

export interface AwakeOptions {
    /** What the app is doing, shown in the system's power tools. At most 200 characters. */
    reason: string;
    /** The default, "system", allows the display to sleep. "display" keeps it on too. */
    level?: AwakeLevel;
    /** Milliseconds or a duration until release, including time asleep. */
    timeout?: number | TimeSpan;
    /** Aborting releases the hold. An already aborted signal rejects the call. */
    signal?: AbortSignal;
}

export type AwakeLevel = "system" | "display";

export interface AwakeHold extends EventTarget {
    readonly reason: string;
    readonly level: AwakeLevel;
    readonly released: boolean;
    release(): void;
    [Symbol.dispose](): void;
    onrelease: ((event: AwakeReleaseEvent) => void) | null;
}

export interface AwakeReleaseEvent extends Event {
    readonly cause: AwakeReleaseCause;
}

export type AwakeReleaseCause = "release" | "timeout" | "abort";
```

## Behavior

- The default level, `"system"`, prevents idle sleep and lets the display turn off. `"display"` keeps both awake. Closing the lid, pressing the power button and choosing Sleep still work.
- Give a short reason that can appear in system tools such as `powercfg /requests`, `pmset -g assertions` or `systemd-inhibit --list`. Holds with the same level and reason share one request. No app permission is required.
- A task can return a value or a promise. Returning, throwing or rejecting releases the hold. For a manual hold, call `release()` or use `using`. Losing the last reference leaves the hold active.
- An [isolate](../guides/isolates.md) needs `"skathi:power"` in its `modules` list. Disposing it releases its holds. A process isolate makes its own requests. When a display hold needs Wayland surfaces, the host holds them on the isolate’s behalf. Both kinds end when the helper exits.
- To find a hold that outlived its task, run the devtools `power` command or use the `sk_power` MCP tool. Each entry in `holds` shows the reason, level, owner, age in milliseconds (`heldMs`) and native backend. A named worker appears as `worker:export`, for example.
- The first release sets `released` and fires one `release` event. Its `cause` is `"release"`, `"timeout"` or `"abort"`. A timeout in milliseconds or a [`TimeSpan`](time-span.md) counts time asleep. Neither a timeout nor an abort cancels the task.
- Minimizing the window, closing a pop-out and updating a component leave the hold active. A full reload or the owning worker ending releases its holds silently. For a screen lock that ends when the window is hidden, see [`navigator.wakeLock`](../web-platform/navigator-wake-lock.md).
- Windows uses power requests and opts out of process throttling while either level is held. On macOS an activity also prevents App Nap.
- On Linux the desktop portal handles both levels. If the portal lacks Inhibit or returns a nonzero response, a display hold uses Wayland idle inhibition on each open window, including windows opened later. It works only while a surface is visible. Without Inhibit, system holds use logind, including on Hyprland. On Sway and Cage they reject with `NotSupportedError`.

## Examples

### Keep a download running with the window hidden

The task runs even if the system refuses the request. Its argument is then a hold with `released` already true.

```ts
import { power } from "skathi:power";

export function download(url: string): Promise<ArrayBuffer> {
  return power.keepAwake({ reason: "Downloading offline maps" }, async () => {
    const response = await fetch(url);
    if (!response.ok) throw new Error(response.statusText);
    return response.arrayBuffer();
  });
}
```

### Keep the display on for a presentation

Without a task, the promise resolves when the system accepts the request. Use this form when the work requires a hold.

```ts
import { power } from "skathi:power";
import { TimeSpan } from "skathi:time";

export async function present(finished: Promise<void>, signal: AbortSignal) {
  using hold = await power.keepAwake({
    reason: "Presenting slides",
    level: "display",
    timeout: TimeSpan.fromMinutes(45),
    signal,
  });
  hold.onrelease = event => console.log(event.cause);
  await finished;
}
```

## Edge cases

- A blank reason, a control character, a bidirectional override or isolate, more than 200 characters, an invalid level, a negative or nonfinite timeout, an invalid signal or a nonfunction task rejects with `TypeError`.
- An already aborted signal rejects with its reason and skips the task. If the signal aborts while the system is considering the request, the manual form rejects with the signal’s reason. The task form runs the task with an already released hold.
- Reloading while a request is pending rejects it with `AbortError` (`ECANCELED`).
- A manual request rejects with `NotSupportedError` (`ENOTSUP`) when the host lacks the power feature or the system lacks the requested mechanism. An OS refusal gives `NotAllowedError` (`EACCES`).
