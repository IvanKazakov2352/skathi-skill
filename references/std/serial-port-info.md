# SerialPortInfo

> A serial port as `serial.list()` and the `connect` and `disconnect` events give it: its path, its name and its USB device.

Source: https://skathi.land/std/serial-port-info/

- Kind: Type (skathi:serial)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
interface SerialPortInfo {
  readonly path: string                 // "/dev/ttyUSB0", "/dev/cu.usbserial-A50285BI", "COM3"
  readonly name: string                 // "USB Serial Device (COM3)", or the USB product's name
  readonly usb?: {
    readonly vendorId: number           // 0x0403
    readonly productId: number          // 0x6001
    readonly serialNumber?: string
    readonly manufacturer?: string
    readonly product?: string
    readonly interface?: number         // the USB interface of the port
  }
  readonly aliases: readonly string[]   // Linux: /dev/serial/by-id/… and by-path/…
}
```

## Behavior

- `path` is what `serial.open()` takes, and the object itself may be given to it.
- `name` is how the system names the port: the device's friendly name on Windows; on Linux and macOS the USB product's name, or the node's when there is none.
- `usb` is there for a port of a USB device. The ids are numbers here; a `usb` rule of sk.config.json writes them as four hex digits. A field the device does not report is left out. `interface` tells the ports of a device with several apart, as a `usb` rule's `interface` does.
- `aliases` lists, on Linux, the links udev makes in `/dev/serial/by-id` and `/dev/serial/by-path`; it is empty on macOS and Windows.

## Limitations

- On Windows `manufacturer` is left out: the system keeps the driver's maker, not the device's.
- On Windows `product` is the name the device reports for the port, which for a device with several ports may be its interface's rather than its own.

## Types

### SerialUsbInfo

What USB says of a port's device.

```ts
export interface SerialUsbInfo {
    readonly vendorId: number;
    readonly productId: number;
    readonly serialNumber?: string;
    readonly manufacturer?: string;
    readonly product?: string;
    /** The USB interface the port belongs to, on a device with several ports. */
    readonly interface?: number;
}
```

## Related

- [serial.list()](serial-list.md)
- [serial.onconnect](serial-events.md)
- [serial.open()](serial-open.md)
