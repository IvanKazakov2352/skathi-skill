# Passkeys

> Signs in with public-key credentials instead of passwords.

Source: https://skathi.land/web-platform/passkeys/

- Kind: API (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/PublicKeyCredential

## Behavior

- Windows Hello, iCloud Keychain, security keys, phones.
- With the relying party named by the app, the client data's `origin` is `https://<rpId>`, which is what the relying party's server should expect.
- A page served over https from the relying party's domain keeps its own origin and needs neither `rp.id` nor `rpId`.

## Examples

### Register a passkey

```ts
const AUTH = "https://auth.example.com";
const begin = await fetch(AUTH + "/passkeys/register/begin", { method: "POST", credentials: "include" });
const json = await begin.json();
const publicKey = PublicKeyCredential.parseCreationOptionsFromJSON({ ...json, rp: { ...json.rp, id: "example.com" } });
const credential = (await navigator.credentials.create({ publicKey })) as PublicKeyCredential;
await fetch(AUTH + "/passkeys/register/finish", {
  method: "POST",
  credentials: "include",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(credential.toJSON()),
});
```

### Sign in with a passkey

```ts
const AUTH = "https://auth.example.com";
const begin = await fetch(AUTH + "/passkeys/login/begin", { method: "POST", credentials: "include" });
const publicKey = PublicKeyCredential.parseRequestOptionsFromJSON({ ...(await begin.json()), rpId: "example.com" });
const assertion = (await navigator.credentials.get({ publicKey })) as PublicKeyCredential;
const res = await fetch(AUTH + "/passkeys/login/finish", {
  method: "POST",
  credentials: "include",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(assertion.toJSON()),
});
```

## Edge cases

- Without `rp.id` or `rpId`, or with an IP address or an invalid domain, `create()` and `get()` reject with `SecurityError`.
- `user.id` must be 1 to 64 bytes, or `create()` rejects with a `TypeError`.
- Without `pubKeyCredParams`, ES256 (`-7`) and RS256 (`-257`) are offered.
- `timeout` is clamped to between 10 seconds and 10 minutes; the default is 5 minutes.
- `mediation: "conditional"`, password credentials and `store()` reject with `NotSupportedError`.

## Limitations

- No conditional mediation (autofill).
- A web page's relying party ID defaults to its own domain. An app has no web origin, so it names the relying party itself: `rp.id` in `create()`, `rpId` in `get()`.
- On macOS the system serves a relying party only to an app associated with its domain: the app must be signed with a provisioning profile that grants the Associated Domains entitlement `webcredentials:<rpId>`, and `https://<rpId>/.well-known/apple-app-site-association` must list the app under `webcredentials`.
- On macOS, without that association, `create()` and `get()` reject with `NotAllowedError` and `isUserVerifyingPlatformAuthenticatorAvailable()` resolves `false`.
- On macOS the client data is the system's own, with the origin `https://<rpId>`.
