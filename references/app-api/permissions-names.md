# appPermissions.names / platform

> The permission names this build knows, and the name of the platform answering for them.

Source: https://skathi.land/app-api/permissions-names/

- Kind: Property (Permissions)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appPermissions.names: string[]
readonly appPermissions.platform: string
```

## Behavior

- `names` is `microphone`, `camera`, `display-capture`, `notifications`, `clipboard-read`, `clipboard-write`, `geolocation` on every platform, also where some read `unsupported`.
- `platform` is `"Windows"`, `"macOS"` or `"Linux"`.

## Examples

### Build a settings list from the names

```ts
import { appPermissions } from "skathi:app";

export const supported = appPermissions.names.filter((name) => appPermissions.query(name) !== "unsupported");
```

## Related

- [appPermissions.list()](permissions-list.md)
- [appPermissions](app-permissions.md)
