# UsbDevice

> An open USB device: claim an interface, then control, bulk and interrupt transfers with a timeout and an `AbortSignal`.

Source: https://skathi.land/std/usb-device/

- Kind: Class (skathi:usb)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/usb/device.rs)

## Syntax

```ts
import { usb } from "skathi:usb";

readonly device.info: UsbDeviceInfo
readonly device.configuration: UsbConfiguration | null
readonly device.configurations: readonly UsbConfiguration[]
device.claimInterface(interfaceNumber: number, options?: { detachKernelDriver?: boolean }): Promise<void>
device.releaseInterface(interfaceNumber: number): Promise<void>
device.selectAlternateInterface(interfaceNumber: number, alternateSetting: number): Promise<void>
device.controlTransferIn(setup: UsbControlSetup, length: number, options?: UsbTransferOptions): Promise<Uint8Array>
device.controlTransferOut(setup: UsbControlSetup, data?: BufferSource | NativeBuffer, options?: UsbTransferOptions): Promise<void>
device.transferIn(endpointNumber: number, length: number, options?: UsbTransferOptions): Promise<Uint8Array>
device.transferOut(endpointNumber: number, data: BufferSource | NativeBuffer, options?: UsbTransferOptions): Promise<void>
device.clearHalt(direction: "in" | "out", endpointNumber: number): Promise<void>
device.reset(): Promise<void>
device.ondisconnect: ((event: Event) => void) | null
device.close(): Promise<void>
device[Symbol.asyncDispose](): Promise<void>

interface UsbControlSetup {
  requestType: "standard" | "class" | "vendor"
  recipient: "device" | "interface" | "endpoint" | "other"
  request: number
  value: number
  index: number
}

interface UsbTransferOptions {
  timeout?: number | TimeSpan
  signal?: AbortSignal
}

interface UsbConfiguration {
  readonly configurationValue: number
  readonly interfaces: readonly {
    readonly interfaceNumber: number
    readonly alternates: readonly {
      readonly alternateSetting: number
      readonly interfaceClass: number
      readonly interfaceSubclass: number
      readonly interfaceProtocol: number
      readonly endpoints: readonly {
        readonly endpointNumber: number          // 1 to 15
        readonly direction: "in" | "out"
        readonly type: "bulk" | "interrupt" | "isochronous"
        readonly packetSize: number
      }[]
    }[]
  }[]
}
```

## Behavior

- [`usb.open()`](usb-open.md) makes it; there is nothing to construct.
- Transfers go only through interfaces the app has claimed. A control transfer with recipient `interface` must name a claimed interface in the low byte of `index`, one with `endpoint` an endpoint of one; `device` and `other` go through the first claimed interface. SET_ADDRESS, SET_DESCRIPTOR, SET_CONFIGURATION, SET_INTERFACE and SET_FEATURE of the standard requests reject with `EFORBIDDEN` in either direction, as the device's setup is the system's: use `selectAlternateInterface()` for an alternate setting.
- `transferIn()` answers one arrival of data, at most `length` bytes: a short packet ends it. The transfer asks the device for `length` rounded up to the endpoint's packet size, and bytes past `length` go to the next `transferIn()` of the endpoint, so none are lost. So do the bytes that came before a timeout or an abort.
- `transferOut()` with empty data sends a zero-length packet, which ends a transfer whose length is a whole number of packets.
- On one endpoint transfers go one after another in the order they were made, up to 64 at a time, the one on the bus included; endpoints are independent of each other. `length` and `data` go up to 16 MiB.
- `timeout` rejects a transfer with `ETIMEDOUT` when it has not ended in time, counted from when it reaches the bus. A time over 30 days is no limit, and without `timeout` a transfer waits as long as the device does. `signal` rejects it with `ECANCELED` (an `AbortError`) when aborted; an aborted signal rejects before anything is sent. The system cannot take back a control transfer once it is on the bus, so an aborted one may still reach the device, and the next control transfer waits until it ends, up to 5 seconds.
- A stalled endpoint rejects with `EPIPE`; `clearHalt()` clears it after the transfers already waiting on it.
- `releaseInterface()` and `selectAlternateInterface()` reject the transfers waiting on the interface's endpoints with `ECANCELED`.
- An alternate setting of a HID interface whose report descriptor has a keyboard, a pointer, a touch screen or a security key, or cannot be read, rejects with `EFORBIDDEN` and releases the interface.
- `reset()` resets the device; the device is gone after it and fires `disconnect`: open it again.
- When the device is unplugged it closes itself: calls that wait reject with `ENODEV`, and the device fires `disconnect`. Every call after it rejects with `ENODEV`, and `close()` passes. A device that comes back is a new one: open it again from [`usb.onconnect`](usb-events.md).
- `close()` rejects the calls that wait with `EIO`, releases the claimed interfaces and settles once the device's thread has let it go. A second `close()` does nothing.
- A reload of the page closes every device the page opened, and an `open()` that finishes after it closes its device and rejects with `AbortError`. A device whose object is collected with no call waiting and no listener is closed then; `await using` closes one at the end of its block.

## Examples

### A vendor request, then a read with a deadline the user can cancel

```ts
await device.controlTransferOut({ requestType: "vendor", recipient: "interface", request: 0x01, value: 0, index: 3 });

const stop = new AbortController();
cancelButton.onclick = () => stop.abort();
const data = await device.transferIn(1, 512, { timeout: 5000, signal: stop.signal });
```

### Recover from a stall

```ts
try {
  await device.transferIn(1, 64);
} catch (e) {
  if ((e as { code?: string }).code !== "EPIPE") throw e;
  await device.clearHalt("in", 1);
}
```

## Edge cases

- `NotAllowedError` with `code` `"EFORBIDDEN"`: an interface no rule allows, a protected class the rule does not name, a HID interface with a blocked collection, or a standard request that changes the device's setup.
- `TypeError` with `code` `"EINVAL"`: an interface that is not claimed, an endpoint it does not have, or 64 transfers already waiting on the endpoint.
- `NotSupportedError` with `code` `"ENOTSUP"`: on Windows, an interface not bound to WinUSB, or `reset()`.
- `NoModificationAllowedError` with `code` `"EBUSY"`: a driver or another program holds the interface.
- `TimeoutError` with `code` `"ETIMEDOUT"`: the transfer did not end within `timeout`.
- `AbortError` with `code` `"ECANCELED"`: the signal aborted the transfer, or the interface was released.
- `code` `"EPIPE"`: the endpoint stalled; call `clearHalt()`.
- `NetworkError` with `code` `"ENODEV"`: the device was unplugged or reset.
- `InvalidStateError` with `code` `"EIO"`: a call after `close()`.
- `RangeError`: an endpoint number outside 1 to 15, a `length` outside 1 to 16 MiB, or a negative `timeout`.

## Limitations

- On Windows an interface can be claimed only while WinUSB is its driver; any other driver rejects with `ENOTSUP`, and `UsbInterfaceInfo.driver` says which one it has. A device of your own gets WinUSB without an installer when its firmware answers the Microsoft OS 2.0 descriptors with the compatible id `WINUSB`; TinyUSB, the ESP-IDF and Zephyr can do that. For a device whose firmware you cannot change, Zadig installs WinUSB for one interface. `reset()` rejects with `ENOTSUP`, as WinUSB has no reset of the whole device.
- On macOS an interface a driver of the system holds cannot be taken, and `detachKernelDriver` does nothing: claim rejects with `EBUSY`. Interfaces with no driver, as a vendor interface has, are claimed as they are.
- Isochronous endpoints are listed but take no transfers, and the configuration cannot be changed: the device stays in the one the system chose.

## Types

### UsbClaimOptions

```ts
export interface UsbClaimOptions {
    /** Linux: take the interface from the kernel's driver while the app holds it; the driver gets it back on release or close. */
    detachKernelDriver?: boolean;
}
```

### UsbInterface

```ts
export interface UsbInterface {
    readonly interfaceNumber: number;
    readonly alternates: readonly UsbAlternateInterface[];
}
```

### UsbTransferOptions

```ts
export interface UsbTransferOptions {
    /** Rejects with `ETIMEDOUT` when the transfer has not ended in time; it counts from when the transfer reaches the bus. */
    timeout?: number | TimeSpan;
    /** Rejects with `ECANCELED` (an `AbortError`) when aborted. */
    signal?: AbortSignal;
}
```

## Related

- [usb.open()](usb-open.md)
- [usb.onconnect](usb-events.md)
