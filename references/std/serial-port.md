# SerialPort

> An open serial port: reads with timeouts, writes, web streams, the settings and the modem lines.

Source: https://skathi.land/std/serial-port/

- Kind: Class (skathi:serial)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/serial/port.rs)

## Syntax

```ts
import { serial } from "skathi:serial";

readonly port.path: string
readonly port.settings: Required<Omit<SerialSettings, "rs485">>
port.read(maxBytes: number, options?: { timeout?: number | TimeSpan; idle?: number | TimeSpan; exact?: boolean }): Promise<Uint8Array>
port.write(data: string | BufferSource | NativeBuffer, options?: { timeout?: number | TimeSpan }): Promise<void>
port.drain(): Promise<void>
port.flush(which?: "input" | "output" | "both"): Promise<void>
readonly port.readable: ReadableStream<Uint8Array>
readonly port.writable: WritableStream<BufferSource | NativeBuffer | string>
port.configure(settings: Partial<SerialSettings>): Promise<Required<Omit<SerialSettings, "rs485">>>
port.setSignals(signals: { dataTerminalReady?: boolean; requestToSend?: boolean; break?: boolean }): Promise<void>
port.getSignals(): Promise<{ clearToSend: boolean; dataSetReady: boolean; dataCarrierDetect: boolean; ringIndicator: boolean }>
port.ondisconnect: ((event: Event) => void) | null
port.close(): Promise<void>
port[Symbol.asyncDispose](): Promise<void>
```

## Behavior

- [`serial.open()`](serial-open.md) makes it; there is nothing to construct.
- Each open port has a thread of its own that waits for bytes, for room to write and for the app at once. Reads run one after another, and so do writes, but a read that waits holds up neither a write nor `setSignals()`, `getSignals()` or `flush()`: start a read, then send the request.
- [`read()`](serial-port-read.md) answers what has come, with a timeout, a pause that ends a frame, or an exact length.
- `write()` sends a string as UTF-8, and settles once the bytes are with the driver. With `timeout` it rejects with `ETIMEDOUT` when they have not gone in time, as on a port with hardware flow control that no one reads; everything the driver still holds is discarded, bytes of earlier writes that had not left yet included, and the error does not say how much went. Call `drain()` before a write that may time out when the earlier bytes matter, and let no other write start between the two. Writes run one after another, and as with reads, a write's `timeout` counts from when it starts going out, not from when it was queued behind another; a time over 30 days is no limit. `drain()` settles once everything written before it has left the port.
- `readable` and `writable` are the same bytes as web streams, for `pipeTo()`, `TextDecoderStream` and `for await`. `readable` reads nothing ahead: bytes leave the driver only when its reader asks, so after `releaseLock()` `read()` loses nothing. Aborting `writable` ends the write going out and discards what the driver still holds, as a timeout does. While a stream is locked, `read()` or `write()` of its direction rejects with `ELOCKED`. Cancelling a reader leaves the port open, and `readable` is a new stream after it.
- `configure()` waits for the writes before it to leave, then changes the settings; it does not wait for reads. It changes everything it is given or nothing: an `rs485` the driver refuses puts the other settings back too, and an absent `rs485` leaves it as it is. `settings` is what the driver applied, read back each time. On macOS the system does not report a speed outside its standard list back, so `settings` shows the one asked for.
- `setSignals()` sets DTR, RTS and break; `break: true` holds the line in break until `break: false`. While `rs485` is on the driver drives RTS, and `requestToSend` rejects with `ELOCKED`. `getSignals()` reads CTS, DSR, DCD and RI. On a Bluetooth port the driver may answer `ENOTSUP`.
- `close()` rejects the calls that wait with `EIO`, discards what has not gone out (call `drain()` first to keep it), ends `readable` without an error, and settles once the port's thread has let it go. A second `close()` does nothing.
- When the device is unplugged the port closes itself: calls that wait reject with `ENODEV`, a stream that reads or writes errors with it, and the port fires `disconnect`. Every call after it rejects with `ENODEV`, and `close()` passes. A device that comes back is not the same port: open it again. Its name may change (`ttyUSB0` to `ttyUSB1`, `COM5` to `COM7`), so allow it by a `usb` rule, wait for it with [`serial.onconnect`](serial-events.md), and open the port the event carries.
- A reload of the page closes every port the page opened, and an `open()` that finishes after it closes its port and rejects with `AbortError`. A port whose object is collected with no call waiting and no `disconnect` listener is closed then; `await using` closes one at the end of its block.

## Examples

### Print lines as they come

```ts
import { serial } from "skathi:serial";

const port = await serial.open("/dev/ttyACM0", { baudRate: 115200 });
const lines = port.readable.pipeThrough(new TextDecoderStream());
let rest = "";
for await (const text of lines) {
  const parts = (rest + text).split("\n");
  rest = parts.pop()!;
  for (const line of parts) log.push(line);
}
```

### Reset a board into its bootloader

The usual ESP32 sequence: EN is wired to RTS and IO0 to DTR through the adapter's transistors.

```ts
import { serial } from "skathi:serial";
import { sleep } from "skathi:time";

await using port = await serial.open("COM5", { baudRate: 115200, dataTerminalReady: false, requestToSend: false });
await port.setSignals({ dataTerminalReady: false, requestToSend: true });
await sleep(100);
await port.setSignals({ dataTerminalReady: true, requestToSend: false });
await sleep(50);
await port.setSignals({ dataTerminalReady: false });
```

### Know when the cable is pulled

```ts
port.ondisconnect = () => {
  status.value = "disconnected";
};
```

## Edge cases

- `NetworkError` with `code` `"ENODEV"`: the device was unplugged.
- `TimeoutError` with `code` `"ETIMEDOUT"`: a write did not finish within its `timeout`.
- `InvalidStateError` with `code` `"ELOCKED"`: `read()` while `readable` is locked, or `write()` while `writable` is.
- `InvalidStateError` with `code` `"EIO"`: a call after `close()`.
- `NotSupportedError`: the driver refused a setting of `configure()` (the message names it; the old settings stay) or a line of `setSignals()`.
- `TypeError` with `code` `"EINVAL"`: `configure()` would leave `rs485` on together with `flowControl: "hardware"`.

## Types

### AppliedSerialSettings

The settings as the driver applied them.

```ts
export type AppliedSerialSettings = Required<Omit<SerialSettings, "rs485">>;
```

### SerialInputSignals

```ts
export interface SerialInputSignals {
    readonly clearToSend: boolean;
    readonly dataSetReady: boolean;
    readonly dataCarrierDetect: boolean;
    readonly ringIndicator: boolean;
}
```

### SerialOutputSignals

```ts
export interface SerialOutputSignals {
    dataTerminalReady?: boolean;
    requestToSend?: boolean;
    /** Holds the line in break until set to `false`. */
    break?: boolean;
}
```

### SerialSettings

```ts
export interface SerialSettings {
    /** Any whole number of bits per second the driver takes. */
    baudRate: number;
    /** 5 to 8. Default 8. */
    dataBits?: number;
    /** Default `"none"`. */
    parity?: Parity;
    /** 1 or 2; 2 does not go with 5 data bits. Default 1. */
    stopBits?: number;
    /** `"hardware"` is RTS/CTS, `"software"` XON/XOFF. Default `"none"`. */
    flowControl?: FlowControl;
    /**
     * RS-485 direction control by the port's driver, Linux only; not with `flowControl: "hardware"`.
     * `null` in `configure()` turns it off. A USB RS-485 adapter switches direction itself and needs none.
     */
    rs485?: Rs485Options | null;
}
```

### SerialWriteOptions

```ts
export interface SerialWriteOptions {
    /** Rejects with `ETIMEDOUT` when the data has not gone out in time, counted from when the write starts; everything the driver still holds is discarded, earlier writes that had not left included. */
    timeout?: number | TimeSpan;
}
```

## Related

- [serial.open()](serial-open.md)
- [port.read()](serial-port-read.md)
