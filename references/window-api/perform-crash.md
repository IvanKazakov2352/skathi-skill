# performCrash()

> Crashes the app: its JavaScript stops for good and the host opens its crash dialog.

Source: https://skathi.land/window-api/perform-crash/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.12.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.12: Arrived in 0.12.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
performCrash(reason?: string): never
```

| Parameter | Type | Description |
| --- | --- | --- |
| `reason` (optional) | `string` | The text the dialog shows under Details. Default: ``"performCrash() was called"``. |

## Behavior

- It is a real crash, the same as a panic in native code: the call does not return, and no JavaScript runs after it. Timers, events and promises stop, and nothing the app drew can be clicked.
- The host then shows its crash dialog, with Restart, Copy report and Close. It is drawn without JavaScript, so it works whatever state the app was in.
- Call it when the app cannot go on and its own error screen cannot be trusted: corrupted state, a failed migration, an invariant that no longer holds. There is no way back from it but a new process.

## Examples

### Stop on state the app cannot recover from

```ts
try {
  await migrateDatabase();
} catch (error) {
  performCrash(`the database migration failed: ${String(error)}`);
}
```
