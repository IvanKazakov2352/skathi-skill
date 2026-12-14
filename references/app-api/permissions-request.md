# appPermissions.request()

> Asks for a permission and resolves with the state read back afterwards, never optimistically.

Source: https://skathi.land/app-api/permissions-request/

- Kind: Method (Permissions)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appPermissions.request(name: string): Promise<"granted" | "denied" | "prompt" | "unsupported">
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `string` | A name from `appPermissions.names`. |

Returns: A promise for the state once the question is answered, the settings page closed, or the wait over.

## Behavior

- Already `granted` or `unsupported`: it resolves at once and shows nothing.
- Microphone on Windows: when a system switch is off, it opens the Settings page and, once the switch is on, goes on to the app's dialog. Otherwise it shows the dialog. A stored Allow grants at once, and a stored Block asks again, so this is the way back from a Block.
- Other permissions on Windows: it opens the matching Settings page (`ms-settings:privacy-webcam`, `privacy-location`, `notifications`) and resolves when the switch moves, or with the unchanged state after 3 minutes.
- In an MSIX package, a `prompt` shows Windows' own question and resolves with the answer; a `denied` opens the Settings page as above. A capability the package does not declare resolves `granted`, since Windows then asks when the device opens.
- For notifications in a macOS app bundle, an explicit request shows the system prompt when permission is undecided. After a denial the user can enable the app in System Settings > Notifications. Posting a notification never prompts.
- On macOS the microphone, camera and screen recording use their respective system permission flows.
- Concurrent requests for one permission share one question.
- Dismissing the app's dialog without answering resolves with `prompt` and stores nothing.

## Examples

### Ask before a call

Call it from a click: the user expects a question right after an action.

```ts
import { appCapture, appPermissions } from "skathi:app";

export async function ensureMicrophone(): Promise<string | null> {
  const state = await appPermissions.request("microphone");
  if (state === "granted") return null;
  return appCapture.permissionHint("microphone") || "The microphone is off for this app.";
}
```

## Edge cases

- An unknown name rejects with a `TypeError`.

## Related

- [appPermissions.query()](permissions-query.md)
- [appPermissions change event](permissions-change.md)
- [appCapture.requestPermission()](capture-request-permission.md)
- [appCapture.permissionHint()](capture-permission-hint.md)
