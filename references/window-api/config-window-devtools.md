# window.devtools

> Turns the devtools connection off or on for this app, overriding the top-level `devtools` key.

Source: https://skathi.land/window-api/config-window-devtools/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "devtools": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `devtools` (optional) | `boolean` | `false` starts no devtools listener and no F12. |

## Behavior

- It sits in the `window` block because it must be read before the app's code runs.
- `SK_DEVTOOLS=1` in the environment overrides it.

## Examples

### Ship without devtools

```ts
{
  "window": { "devtools": false }
}
```

## Related

- [window](config-window.md)
