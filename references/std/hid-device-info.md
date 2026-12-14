# HidDeviceInfo

> A USB HID interface as `hid.list()` and the `connect` and `disconnect` events give it: its USB ids and the collections the rules open.

Source: https://skathi.land/std/hid-device-info/

- Kind: Type (skathi:hid)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
interface HidDeviceInfo {
  readonly id: string                    // the same while the device stays plugged in
  readonly vendorId: number              // 0x1209
  readonly productId: number             // 0x0001
  readonly product?: string
  readonly manufacturer?: string
  readonly serialNumber?: string
  readonly interface?: number            // the USB interface number
  readonly collections: readonly HidCollection[]
}

interface HidCollection {
  readonly usagePage: number             // 0xff00
  readonly usage: number
  readonly inputReports: readonly number[]   // report ids; [0] when the device does not number them
  readonly outputReports: readonly number[]
  readonly featureReports: readonly number[]
}
```

## Behavior

- The object itself may be given to `hid.open()`.
- `collections` are the top-level collections of the interface's report descriptor that the rules open, less the blocked ones. A device that numbers its reports lists their ids; one that does not lists `0`.
- The ids are numbers here; a rule of sk.config.json writes them as four hex digits. A field the device does not report is left out.

## Related

- [hid.list()](hid-list.md)
- [hid.onconnect](hid-events.md)
- [hid.open()](hid-open.md)
