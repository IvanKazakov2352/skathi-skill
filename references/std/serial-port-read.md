# port.read()

> Waits for bytes and answers what came: with a timeout, until the line goes quiet, or an exact count.

Source: https://skathi.land/std/serial-port-read/

- Kind: Function (skathi:serial)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import { serial } from "skathi:serial";

port.read(maxBytes: number, options?: SerialReadOptions): Promise<Uint8Array>

interface SerialReadOptions {
  timeout?: number | TimeSpan   // milliseconds for the first byte; with exact, for all of them
  idle?: number | TimeSpan      // milliseconds of quiet after the first byte that end the read
  exact?: boolean               // wait for maxBytes bytes
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `maxBytes` | `number` | The most bytes to answer, from 1 to 16 MiB. |
| `options` | `SerialReadOptions` | Times are milliseconds, fractions too, or a `TimeSpan` from `skathi:time`. |

Returns: The bytes that came; an empty `Uint8Array` when `timeout` passed before the first one.

## Behavior

- Without options the read waits for at least one byte and answers what has come, up to `maxBytes`.
- `timeout` is how long to wait for the first byte. A device that says nothing is an ordinary outcome, so the read answers an empty array rather than rejecting.
- `idle` keeps the read going after the first byte until the line has been quiet that long or `maxBytes` have come: the end of a reply that carries no length. It is not Modbus's 3.5-character gap: a USB adapter hands bytes to the host in batches, an FTDI chip every 16 ms by default, so the pause the host sees is not the pause on the wire. Make `idle` longer than the adapter's batching.
- `exact: true` waits for `maxBytes` bytes. `timeout` then counts for the whole call and, when it passes, the read answers what came in time. For a reply of known length this is surer than `idle`; with both, the read also ends when the line goes quiet, as it does after a short error reply.
- Reads run one after another; a read's time counts from when it starts, not from when it was queued behind another, as a write's does. A time over 30 days is no limit.

## Examples

### A Modbus RTU request and its reply

Function 3 answers 5 bytes plus 2 for each register, and an error answers 5 bytes in all, so the read waits for the full length and stops early when the line goes quiet. A USB RS-485 adapter switches direction itself; on a board's own UART wired to a transceiver, open the port with `rs485: {}` (Linux) so the driver drops RTS as soon as the request has gone out.

```ts
import { serial } from "skathi:serial";

await using port = await serial.open("/dev/ttyUSB0", { baudRate: 9600, parity: "even" });

async function readHolding(unit: number, first: number, count: number): Promise<Uint8Array> {
  const request = withCrc([unit, 3, first >> 8, first & 0xff, count >> 8, count & 0xff]);
  await port.flush("input");
  await port.write(request);
  const reply = await port.read(5 + 2 * count, { exact: true, timeout: 1000, idle: 50 });
  if (reply.length === 0) throw new Error(`unit ${unit} did not answer`);
  if (reply[1]! & 0x80) throw new Error(`unit ${unit}: exception ${reply[2]}`);
  return reply.subarray(3, 3 + 2 * count);
}
```

### Read a prompt that ends when the device stops talking

```ts
const banner = new TextDecoder().decode(await port.read(4096, { timeout: 2000, idle: 100 }));
```

## Edge cases

- `RangeError`: `maxBytes` of 0 or over 16 MiB, or a negative time.
- `InvalidStateError` with `code` `"ELOCKED"`: `readable` is locked.

## Related

- [SerialPort](serial-port.md)
- [serial.open()](serial-open.md)
