# serial.open()

> Opens a serial port sk.config.json allows, for this app alone, with the speed and framing given.

Source: https://skathi.land/std/serial-open/

- Kind: Function (skathi:serial)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/serial/watch.rs)

## Syntax

```ts
import { serial } from "skathi:serial";

serial.open(port: string | SerialPortInfo, options: SerialOpenOptions): Promise<SerialPort>

interface SerialOpenOptions {
  baudRate: number                               // any whole number the driver takes
  dataBits?: number                              // 5 to 8; default 8
  parity?: "none" | "even" | "odd" | "mark" | "space"
  stopBits?: number                              // 1 or 2; default 1
  flowControl?: "none" | "hardware" | "software" // RTS/CTS or XON/XOFF
  dataTerminalReady?: boolean                    // default true
  requestToSend?: boolean                        // default true
  rs485?: Rs485Options | null                    // Linux: direction control by the driver
}

interface Rs485Options {
  rtsOnSend?: boolean                            // default true: RTS high while sending
  delayBeforeSend?: number | TimeSpan            // whole milliseconds, 0 to 100; default 0
  delayAfterSend?: number | TimeSpan             // whole milliseconds, 0 to 100; default 0
  receiveOwn?: boolean                           // default false
  termination?: boolean                          // default false: the built-in terminator
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `port` | `string \| SerialPortInfo` | A path under `/dev` on Linux and macOS (`/dev/ttyUSB0`, `/dev/ttyACM0`, `/dev/serial/by-id/…`, `/dev/cu.usbmodem1101`), a port name on Windows (`COM3`), or a [`SerialPortInfo`](serial-port-info.md) from `serial.list()` or a `connect` event, which opens its `path`. |
| `options` | `SerialOpenOptions` | The settings, with the names Web Serial uses. A setting no port has (`baudRate: 0`, `dataBits: 9`, 2 stop bits with 5 data bits) rejects with `EINVAL`; one the driver refuses rejects with `ENOTSUP`, naming it. `mark` and `space` parity are not on macOS. |

Returns: A [`SerialPort`](serial-port.md) whose `settings` are what the driver applied.

## Behavior

- A port opens only if a rule of [`"permissions.serial"`](../sk-config.md#permissions) in sk.config.json names it: a path (`"/dev/ttyUSB0"`, `"/dev/serial/by-id/usb-FTDI_FT232R_A50285BI-if00-port0"`, `"/dev/cu.usbserial-1410"`) or a port name (`"COM3"`), where `*` stands for the rest of a name and never for a `/` (`"/dev/ttyUSB*"`, `"COM1*"`). `{ "windows": …, "macos": …, "linux": … }` gives one rule per platform, and `"*"` allows any serial port, which `sk check` warns about (SK6010). A link is allowed by its own path or by the device it leads to, and on Linux a device by the links to it in `/dev/serial/by-id` and `by-path`, so a rule for a by-id link also opens `/dev/ttyACM0` when that is where the link leads. `{ "usb": { "vendorId": "0403", "productId": "6001", "serialNumber": "A50285BI" } }` allows the ports of a USB device under whatever name it gets: the ids are four hex digits, as lsusb and Device Manager print them, `productId`, `serialNumber` and `interface` may be left out, and the rule cannot share an entry with platform keys. A `vendorId` alone allows every device built on that chip, someone else's modem included, which `sk check` warns about (SK6011); `serialNumber` tells two of the same adapter apart, and `interface` the ports of one device. `serialNumber` is compared exactly as the device reports it, except on Windows, which reports it in capitals and compares it without case. With a `usb` rule, the port's device is looked up by the port's name before it opens, so a board no rule names is never reset by DTR, and again once it is open, so a device that took the name in between is refused. The rules are the same under `sk dev`. An app embedded in another program opens what that program allows with `Builder::allow_serial()` and `Builder::allow_serial_usb()` instead, and the `serial` feature of the `skathi` crate must be on. `"permissions.fs"` does not open a port for `skathi:serial`: one is about files, the other about ports.
- Only a port with a device behind it opens, whatever the rules say, so `"*"` or `"/dev/*"` never reaches the user's terminal. On Linux that is a tty with a device in sysfs (`/sys/dev/char/<major>:<minor>/device`): pseudo-terminals, virtual consoles, `/dev/console` and `/dev/tty` are refused. On macOS it is a callout device IOKit lists for a serial port (`/dev/cu.*`); `/dev/tty.*` is refused with a hint to use its `cu.*` twin, as it waits for a carrier. On Windows it is a name the system lists under `HARDWARE\DEVICEMAP\SERIALCOMM` that opens as a character device and answers as a comm port; `\\.\COM10` and `COM10` are the same port.
- A path is checked before the system is asked: an absolute path under `/dev` without `.` or `..` parts, or a bare port name on Windows. A link is resolved, and where it leads must be under `/dev` too. The port opens without following a link, and its device number is compared with the one checked and with the link resolved again, so a link swapped in between, or an adapter plugged out and another in, is refused with `EFORBIDDEN`.
- A port is this app's alone while it is open. On Windows the system lets no one else open it. On Linux and macOS the port is locked with `TIOCEXCL` and `flock()`, and the app keeps its own list, so a second `open()` of the same device rejects with `EBUSY`. On every platform an `open()` made while this app's port on the device is still closing, after `close()` or a reload, waits up to two seconds for it to let go. A program that opens a port without locking it is not seen: ModemManager and brltty on Linux take new USB adapters for a moment or for good; disable them for your adapter (a udev rule with `ENV{ID_MM_DEVICE_IGNORE}="1"`, or removing brltty) when a port answers with nothing.
- DTR and RTS are raised as the port opens, as the system and Web Serial do, and many boards (Arduino, ESP32) reset when DTR rises. `dataTerminalReady: false` lowers it right after the open. On Linux and macOS the kernel raises both lines as it opens the port, so a short pulse passes all the same.
- The port is set raw: no echo, no line editing, no translation of line ends, and the carrier is ignored. A byte with a parity or framing error comes as it is. What the port keeps after it closes, such as lowering the lines (HUPCL) or an FTDI latency timer, is left as the system has it.
- `rs485` hands the direction of a half-duplex RS-485 bus to the UART's driver: it raises RTS, which drives the transceiver's DE pin, while a frame goes out and drops it after the last bit, so a reply that comes right after is not missed. `rtsOnSend: false` is for a transceiver wired the other way round, `delayBeforeSend` and `delayAfterSend` hold RTS a few milliseconds longer for a slow transceiver, `receiveOwn` lets the app hear its own frames (to check them for collisions), and `termination` switches on a board's built-in terminator. It works on Linux, on a UART whose driver does RS-485 (the 8250 family with RS-485 set up, i.MX, STM32, the Raspberry Pi's PL011 and others). A driver without it, an option the driver does not take, macOS and Windows reject with `ENOTSUP` and leave the port as it was; `open()` then opens nothing, and on macOS and Windows the device is not even opened, so DTR does not rise. A USB RS-485 adapter (FTDI, CH340 or CP2102 with a transceiver) switches direction itself and needs no `rs485`. It does not go with `flowControl: "hardware"`, as both drive RTS (`EINVAL`), and while it is on `setSignals({ requestToSend })` rejects with `ELOCKED`. A port found with RS-485 already on, set up at boot or left by another program, counts as on even when `open()` did not ask for it. `configure({ rs485: null })` turns it off, and `close()` puts back what the port had before the app opened it, as the setting outlives the open port.
- At most 32 ports are open at once; the next `open()` rejects with `EMFILE`.
- A call rejects with an `Error` whose `code` says what happened, `osError` the system's own number and `path` the port: `"EFORBIDDEN"` (`NotAllowedError`: no rule names the port, it is not a serial port, or what opened is not what was checked), `"ENOENT"` (`NotFoundError`), `"EBUSY"` (this app or another process holds it), `"EACCES"` (the system does not let the user open it; on Linux, a user outside the `dialout` group), `"EINVAL"` (`TypeError`: a setting no port has), `"ENOTSUP"` (`NotSupportedError`: the driver refused a setting or a call; the message names it), `"EMFILE"` (32 ports are open), `"ENODEV"` (`NetworkError`: the device was unplugged), `"ETIMEDOUT"` (`TimeoutError`: a write did not finish in time), `"ELOCKED"` (`InvalidStateError`: a stream holds the direction) and `"EIO"` (`InvalidStateError`: a call after `close()`).
- `sk check` reports an import of `skathi:serial` in an app with no `"permissions.serial"` as the error SK6001, a rule for any port (`"*"`, `"/dev/*"`, `"COM*"`) as the warning SK6010, a `usb` rule with only `vendorId` as the warning SK6011, and a package in node_modules that imports it as the warning SK6005.

## Examples

### Open a board by its stable name

sk.config.json: "permissions": { "serial": [{ "linux": "/dev/serial/by-id/usb-Espressif_*", "windows": "COM*", "macos": "/dev/cu.usbmodem*" }] }

```ts
import { serial } from "skathi:serial";

await using port = await serial.open(path, { baudRate: 115200, dataTerminalReady: false });
await port.write("version\n");
const reply = new TextDecoder().decode(await port.read(256, { timeout: 500, idle: 30 }));
```

## Edge cases

- `NotAllowedError` with `code` `"EFORBIDDEN"`: no rule names the port, it is not a serial port, it is `/dev/tty.*` on macOS, or a link changed between the check and the open. A path no rule names is refused before the app learns anything of it: whether it exists, is a port, or where a link there leads.
- `NotFoundError`: there is no such port, or a `COM` name the system does not list.
- `NoModificationAllowedError` with `code` `"EBUSY"`: the port is open in this app or locked by another process.
- `NotSupportedError`: the host was built without the `serial` feature, or the driver refused a setting. Hosts that `sk build` uses have the feature.
- `TypeError`: `options.baudRate` is missing, a setting is not a number or one of the names above, or `flowControl: "hardware"` comes with `rs485` or on a port that already has RS-485 on (`code` `"EINVAL"`).
- `RangeError`: `baudRate`, `dataBits` or `stopBits` is negative or not a whole number, or an `rs485` delay is not a whole number of milliseconds from 0 to 100.
- `NotSupportedError` with `code` `"ENOTSUP"` for `rs485`: the port has no direction control of its own, the driver does not take one of the options, or the app runs on macOS or Windows. Nothing stays open.

## Types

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

## Related

- [SerialPort](serial-port.md)
- [port.read()](serial-port-read.md)
- [serial.list()](serial-list.md)
- [serial.onconnect](serial-events.md)
