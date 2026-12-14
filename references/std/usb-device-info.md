# UsbDeviceInfo

> A USB device as `usb.list()` and the `connect` and `disconnect` events give it: its ids, strings and the interfaces of its active configuration.

Source: https://skathi.land/std/usb-device-info/

- Kind: Type (skathi:usb)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
interface UsbDeviceInfo {
  readonly id: string                    // the same while the device stays plugged in
  readonly vendorId: number              // 0x1209
  readonly productId: number             // 0x0001
  readonly deviceClass: number
  readonly deviceSubclass: number
  readonly deviceProtocol: number
  readonly deviceVersion: number         // bcdDevice: 0x0200 is 2.00
  readonly usbVersion: number            // bcdUSB: 0x0210 is USB 2.1
  readonly product?: string
  readonly manufacturer?: string
  readonly serialNumber?: string
  readonly interfaces: readonly UsbInterfaceInfo[]
}

interface UsbInterfaceInfo {
  readonly interfaceNumber: number
  readonly interfaceClass: number        // 0xff: vendor-specific
  readonly interfaceSubclass: number
  readonly interfaceProtocol: number
  readonly name?: string
  readonly driver?: string               // Windows and Linux: "WinUSB", "usbhid", "cdc_acm"…
}
```

## Behavior

- The object itself may be given to `usb.open()`.
- The ids are numbers here; a rule of sk.config.json writes them as four hex digits. A field the device or the system does not report is left out.
- `driver` is the driver the system bound to the interface. On Windows only an interface with `WinUSB` can be claimed.

## Related

- [usb.list()](usb-list.md)
- [usb.onconnect](usb-events.md)
- [usb.open()](usb-open.md)
