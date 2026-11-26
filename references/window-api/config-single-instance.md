# singleInstance

> Keeps one running copy of the app: a second launch hands its arguments to the first and exits.

Source: https://skathi.land/window-api/config-single-instance/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.2.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "singleInstance": boolean }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `singleInstance` (optional) | `boolean` | Top-level key of `sk.config.json`. Default: ``false``. |

## Behavior

- The lock is keyed by the app's `id`.
- A second launch forwards its arguments, working directory and URL, exits with code 0 and opens no window. The first instance receives them as a launch event with `source: "second-instance"`, or `"open-url"` when a link started it.
- If the first instance does not answer within 5 s, the second launch exits with code 2. If it is closing, the second launch waits up to 6 s and starts afresh.
- `SK_SINGLE_INSTANCE=0` in the environment turns it off.

## Examples

### Open files in the running editor

```ts
{
  "id": "com.example.writer",
  "singleInstance": true,
  "raiseOnSecondInstance": true
}
```

## Related

- [raiseOnSecondInstance](config-raise-on-second-instance.md)
- [id](config-id.md)
