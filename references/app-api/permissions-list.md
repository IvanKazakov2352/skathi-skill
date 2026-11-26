# appPermissions.list()

> Returns every permission with its state, whether it can be requested, and whether the system denies it.

Source: https://skathi.land/app-api/permissions-list/

- Kind: Method (Permissions)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appPermissions.list(): PermissionRow[]

interface PermissionRow {
  name: string;
  state: "granted" | "denied" | "prompt" | "unsupported";
  canRequest: boolean;
  deniedBySystem?: boolean;
}
```

Returns: One row per name in `appPermissions.names`, in that order.

## Behavior

- `canRequest` is `false` for `granted` and `unsupported`, `true` otherwise: a request can show a prompt, or open the settings page where the user can change a denial.
- `deniedBySystem` is `true` when the state is `denied` because of a system switch rather than the user's Block in the app's own dialog.

## Examples

### Log what the app may use

```ts
import { appPermissions } from "skathi:app";

for (const row of appPermissions.list()) {
  if (row.state !== "unsupported") console.log(`${row.name}: ${row.state}`);
}
```

## Related

- [appPermissions.query()](permissions-query.md)
- [appPermissions.names / platform](permissions-names.md)
- [appPermissions](app-permissions.md)
