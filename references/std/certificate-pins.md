# certificatePins

> Accept only specific leaf certificates for one HTTPS or WSS origin, including a server's own self-signed certificate.

Source: https://skathi.land/std/certificate-pins/

- Kind: Object (skathi:network)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `network` reads the same state and fires `change`, `online` and `offline` as on the page, and `navigator.connection` is there too. Sockets connect under the same rules, and the ones a worker opened close when it ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { certificatePins, type CertificatePins } from "skathi:network";

/** Accept this leaf fingerprint for the exact HTTPS or WSS origin. Returns true if added. */
certificatePins.add(origin: string, fingerprint: string): boolean
certificatePins.remove(origin: string, fingerprint: string): boolean
certificatePins.list(): { origin: string; fingerprint: string; }[]

export interface CertificatePins {
    /** Accept this leaf fingerprint for the exact HTTPS or WSS origin. Returns true if added. */
    add(origin: string, fingerprint: string): boolean;
    remove(origin: string, fingerprint: string): boolean;
    list(): {
        origin: string;
        fingerprint: string;
    }[];
}
```

## Behavior

- Use the SHA-256 fingerprint of the full DER leaf certificate. Read it on the server with `openssl x509 -in server.pem -noout -fingerprint -sha256`. Pass the 64 hex digits, with or without the colons between bytes. Either case works.
- A pin replaces the platform's chain and hostname checks, including certificate expiry. A matching leaf is enough. A different leaf fails even with a publicly trusted chain. Check the fingerprint independently before adding it. Renewing a certificate changes the pin even if the public key stays the same.
- Each origin includes the scheme, host and port. Use a separate pin for `wss://`. Redirects use the destination's rules. Each new request uses the current set of pins and can reuse only a connection made with that set. Pinned requests bypass the HTTP cache. A request with `only-if-cached` fails without dialing. Changing pins leaves open streams and WebSockets alone.
- `add` and `remove` return whether the set changed. Add the next certificate before removing the old one. Removing the last pin restores system checks. `list()` returns a snapshot with lowercase hex fingerprints. The app and its workers share the pins until removal or process exit. Store verified pins yourself to restore them on launch.
- On refusal, check `certificateFingerprint` and `certificateOrigin` on the app's `fetch` error or WebSocket `error` event. On a pin mismatch these describe the actual peer. When a recognized certificate verification failure leaves no peer certificate, a diagnostic TLS handshake uses the same IP address and port without another DNS lookup or any request. It has at most 500 ms within the remaining connect budget. Its certificate can differ or be unavailable. A failed diagnostic preserves the original error. Never trust a diagnostic automatically.
- The Rust embedder has `sk_app::embed::{add_certificate_pin, remove_certificate_pin, certificate_pins}`. C has `skathi_add_certificate_pin`, `skathi_remove_certificate_pin` and `skathi_visit_certificate_pins`. [Isolates](../guides/isolates.md#network) receive their own pins through grants.

## Examples

### Use a fingerprint verified on the server

```ts
import { certificatePins } from "skathi:network";

export async function connect(verifiedFingerprint: string) {
  const origin = "https://192.168.1.20:8443";
  certificatePins.add(origin, verifiedFingerprint);
  return fetch(origin + "/library");
}
```

## Limitations

- Pins apply to `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, the diagnostics sender and network image loads through `<img>` and CSS `url()`. Only `fetch` and `WebSocket` can trigger a diagnostic handshake. For `skathi:image`, fetch the bytes first.
- Direct `<video>` and `<audio>` URLs go to Media Foundation on Windows, AVFoundation on macOS and GStreamer on Linux. Those players and embedded WebViews use their own trust settings. `TcpSocket` has no TLS support.

## Related

- [network](network.md)
- [TlsOptions](tls-options.md)
