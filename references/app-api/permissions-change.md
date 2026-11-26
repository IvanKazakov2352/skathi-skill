# appPermissions change event

> Fires on `appPermissions` when a permission's state changes, from a prompt, a Settings switch or the app's own store.

Source: https://skathi.land/app-api/permissions-change/

- Kind: Event (Permissions)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appPermissions.addEventListener("change", (event: Event & { name: string; state: string }) => void)
```

## Behavior

- `event.name` is the permission and `event.state` its new state.
- It mirrors the standard `PermissionStatus` `change` event of each permission, re-dispatched in one place.
- On Windows, a privacy switch flipped in Settings fires it while the app runs.

## Examples

### React to the microphone being switched off

```ts
import { appPermissions } from "skathi:app";

appPermissions.addEventListener("change", (event) => {
  const { name, state } = event as Event & { name: string; state: string };
  if (name === "microphone" && state === "denied") console.warn("The microphone was switched off for this app.");
});
```

## Limitations

- On Linux, it never fires: no state changes while the app runs.

## Related

- [appPermissions](app-permissions.md)
- [appPermissions.query()](permissions-query.md)
