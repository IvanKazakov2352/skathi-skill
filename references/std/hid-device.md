# HidDevice

> An open HID interface: input reports as events, output and feature reports with timeouts.

Source: https://skathi.land/std/hid-device/

- Kind: Class (skathi:hid)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/hid/device.rs)

## Syntax

```ts
import { hid } from "skathi:hid";

readonly device.info: HidDeviceInfo
device.oninputreport: ((event: HidInputReportEvent) => void) | null
device.sendReport(reportId: number, data: BufferSource | NativeBuffer, options?: { timeout?: number | TimeSpan }): Promise<void>
device.sendFeatureReport(reportId: number, data: BufferSource | NativeBuffer, options?: { timeout?: number | TimeSpan }): Promise<void>
device.receiveFeatureReport(reportId: number, options?: { timeout?: number | TimeSpan; length?: number }): Promise<Uint8Array>
device.getReportDescriptor(): Promise<Uint8Array>
device.ondisconnect: ((event: Event) => void) | null
device.close(): Promise<void>
device[Symbol.asyncDispose](): Promise<void>

interface HidInputReportEvent extends Event {
  readonly reportId: number    // 0 when the device does not number its reports
  readonly data: Uint8Array    // without the id
  readonly dropped: number     // reports lost just before this one
}
```

## Behavior

- [`hid.open()`](hid-open.md) makes it; there is nothing to construct.
- The report id is never part of `data`: it is `reportId` in an event and the first argument of a call. A device that does not number its reports uses id 0.
- Input reports come as `inputreport` events while there is a listener or `oninputreport`; a report that comes with none is lost. Up to 256 reports wait for the page; past that the oldest are dropped, and the next event counts them in `dropped`. A report of a collection the rules did not open is dropped too.
- `sendReport()` and `sendFeatureReport()` pad `data` with zeros to the length the descriptor declares for the report. They reject with `EINVAL` for a report the device does not have, id 0 on a device that numbers its reports, or `data` longer than the report.
- `receiveFeatureReport()` answers the report's data without the id, as long as the descriptor declares it. `length` (1 to 4096) asks for that many bytes instead, for a device whose descriptor is wrong about it.
- Calls go out one after another. `timeout` rejects a call with `ETIMEDOUT` when the device has not answered in time; the report may or may not have gone. A time over 30 days is no limit, and without `timeout` a call waits as long as the device does.
- `getReportDescriptor()` answers the descriptor as the device gave it, for a parser of the app's own. Windows does not keep it: there it rejects with `ENOTSUP`.
- When the device is unplugged it closes itself: calls that wait reject with `ENODEV`, and the device fires `disconnect`. Every call after it rejects with `ENODEV`, and `close()` passes. A device that comes back is a new one: open it again from [`hid.onconnect`](hid-events.md).
- `close()` rejects the calls that wait with `EIO` and settles once the device's thread has let it go. A second `close()` does nothing.
- A reload of the page closes every device the page opened, and an `open()` that finishes after it closes its device and rejects with `AbortError`. A device whose object is collected with no call waiting and no listener is closed then; `await using` closes one at the end of its block.

## Examples

### Ask and wait for the answer

```ts
import type { HidDevice, HidInputReportEvent } from "skathi:hid";

function next(device: HidDevice, id: number, ms: number): Promise<Uint8Array | null> {
  return new Promise((done) => {
    const on = (e: HidInputReportEvent) => {
      if (e.reportId !== id) return;
      device.removeEventListener("inputreport", on);
      clearTimeout(timer);
      done(e.data);
    };
    const timer = setTimeout(() => (device.removeEventListener("inputreport", on), done(null)), ms);
    device.addEventListener("inputreport", on);
  });
}

const answer = next(device, 1, 1000);
await device.sendReport(1, Uint8Array.of(0x10));
const data = await answer;
```

### Read and write a setting

```ts
await device.sendFeatureReport(3, Uint8Array.of(0x01, 0x40));
const now = await device.receiveFeatureReport(3, { timeout: 500 });
```

## Edge cases

- `TypeError` with `code` `"EINVAL"`: a report the collections do not have, id 0 on a device that numbers its reports, or `data` longer than the report.
- `NotAllowedError` with `code` `"EFORBIDDEN"`: a report of a collection the rules did not open.
- `TimeoutError` with `code` `"ETIMEDOUT"`: the device did not answer within `timeout`.
- `NetworkError` with `code` `"ENODEV"`: the device was unplugged.
- `InvalidStateError` with `code` `"EIO"`: a call after `close()`.
- `RangeError`: a report id over 255, a negative `timeout`, or a `length` outside 1 to 4096.

## Limitations

- On Windows each top-level collection of an interface is a device of its own; they are put back together here, so one `HidDevice` is one interface. The system keeps keyboards and mice for itself and opens them to no program. It does not keep the report descriptor: `getReportDescriptor()` rejects with `ENOTSUP`.
- On Windows a report is as long as the end of its last field: the system does not keep constant padding after it, so a report whose descriptor ends in padding comes that many bytes shorter than on Linux and macOS, and takes that many fewer. On a system that keeps its parsed descriptors in a form this module does not know, every report of a kind is as long as the collection's longest one.

## Types

### HidCallOptions

```ts
export interface HidCallOptions {
    /** Rejects with `ETIMEDOUT` when the device has not answered in time; the report may or may not have gone. */
    timeout?: number | TimeSpan;
}
```

### HidReceiveOptions

```ts
export interface HidReceiveOptions extends HidCallOptions {
    /** Bytes to ask for, without the id; for a device whose descriptor gives the wrong length. */
    length?: number;
}
```

## Related

- [hid.open()](hid-open.md)
- [hid.onconnect](hid-events.md)
