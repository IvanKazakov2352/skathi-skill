# os

> Reads the operating system synchronously: platform, architecture, release, host name, home and temp folders, and the double-click interval.

Source: https://skathi.land/std/os/

- Kind: Object (skathi:os)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/os.rs)

## Syntax

```ts
import { os } from "skathi:os";

readonly os.platform: "win32" | "darwin" | "linux"
/** The architecture this app's process was built for. */
readonly os.arch: "x64" | "arm64"
/** The machine's own architecture, also when the process runs translated (Prism, Rosetta). */
readonly os.machineArch: "x64" | "arm64"
/** `"10.0.26100"` on Windows, `"15.1"` on macOS, the kernel's release on Linux. */
readonly os.release: string
/** The Linux distribution from os-release; null elsewhere and when the file is missing. */
readonly os.distro: { readonly name: string; readonly version: string; readonly id: string; } | null
readonly os.hostname: string
readonly os.homedir: string
readonly os.tmpdir: string
/** The user's double-click time in milliseconds, the default of a key map's `doubleClickMs`. */
readonly os.doubleClickInterval: number
```

## Behavior

- The values are synchronous and use Node's names, so code and packages written against `process.platform` and `os.arch()` read the same strings.
- `navigator.userAgentData` stays for code written for a browser. Its `getHighEntropyValues()` is asynchronous and reports Chromium's `platformVersion`, not the OS release.
- `platform` is `"win32"` on Windows, `"darwin"` on macOS and `"linux"` on Linux.
- `arch` is the architecture the host was built for, on every platform.
- `machineArch` is the machine's own architecture. On Windows it is the CPU, also for an x64 app on Arm (Prism). On macOS it is the CPU, also under Rosetta. On Linux it is the kernel's machine.
- `arch` and `machineArch` differ when the app runs translated: an x64 build on Windows on Arm or under Rosetta reads `arch: "x64"`, `machineArch: "arm64"`.
- `release` is `"10.0.26100"` on Windows (major, minor, build), `"15.1"` on macOS (the product version) and the kernel release on Linux, for example `"6.8.0-45-generic"`.
- `distro` is the Linux distribution: `NAME`, `VERSION_ID` and `ID` of `/etc/os-release`, or of `/usr/lib/os-release` when the first is missing. The object is frozen. A field the file does not have is an empty string.
- `hostname` is the DNS host name on Windows and the result of `gethostname` on macOS and Linux.
- `homedir` is the user's profile folder on Windows and `$HOME` on macOS and Linux.
- `tmpdir` is the user's temp folder on Windows, `$TMPDIR` on macOS, and `$TMPDIR`, else `/tmp`, on Linux. It has no trailing separator.
- `doubleClickInterval` is the user's double-click time in milliseconds: `GetDoubleClickTime()` on Windows, `NSEvent.doubleClickInterval` on macOS, and GNOME's `org.gnome.desktop.peripherals.mouse double-click` on Linux (400 where it cannot be read). It is the default of a key map's `doubleClickMs`, so a double click there agrees with the rest of the system.
- The values are read once, on first use, and do not change while the app runs, except `doubleClickInterval` on Windows and macOS, which is read at each access and follows a change in the system settings.
- The app's own folders are in [`appStorage`](../app-api/app-storage.md).
- The module also exports `OS`, the class of `os`, for `instanceof` checks. It has no constructor to call.

## Examples

### Wait out a double click before a single click acts

```ts
import { os } from "skathi:os";

let pending = 0;
export function onPictureClick(event: MouseEvent, pause: () => void, fullscreen: () => void): void {
  clearTimeout(pending);
  if (event.detail === 2) fullscreen();
  else pending = setTimeout(pause, os.doubleClickInterval);
}
```

### Pick the download for this machine

`machineArch` picks the native build even when the running app is translated.

```ts
import { os } from "skathi:os";

const extension = { win32: "exe", darwin: "dmg", linux: "AppImage" } as const;

export function installerName(version: string): string {
  return `notes-${version}-${os.platform}-${os.machineArch}.${extension[os.platform]}`;
}
```

### Describe the system in a bug report

```ts
import { os } from "skathi:os";

export function describeSystem(): string {
  const system = os.distro ? `${os.distro.name} ${os.distro.version}` : os.platform;
  const translated = os.arch === os.machineArch ? "" : ` (${os.arch} app on ${os.machineArch})`;
  return `${system} ${os.release}${translated}`;
}
```

### Shorten a path under the home folder

```ts
import { os } from "skathi:os";

export function displayPath(path: string): string {
  return os.homedir !== "" && path.startsWith(os.homedir) ? "~" + path.slice(os.homedir.length) : path;
}
```

## Edge cases

- `distro` is `null` on Windows and macOS. On Linux it is `null` without an os-release file, or when the file has neither `NAME` nor `ID`.
- No property throws. `release`, `hostname` and `homedir` are an empty string when the OS does not answer.
- `machineArch` equals `arch` when the OS does not answer or reports another architecture.
- A `tmpdir` that is a root (`/`, `C:\`) keeps its separator.

## Related

- [runtime](runtime.md)
- [app](app.md)
- [network](network.md)
