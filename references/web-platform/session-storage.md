# sessionStorage

> Key-value string storage that lasts for the session.

Source: https://skathi.land/web-platform/session-storage/

- Kind: Property (Storage and files)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/sessionStorage

## Syntax

```ts
sessionStorage: Storage
```

## Examples

### Keep a wizard's progress while the app runs

The step survives route changes and unmounted components, and the next launch starts over.

```ts
const KEY = "onboarding.step";

export function currentStep(): number {
  return Number(sessionStorage.getItem(KEY) ?? 0);
}

export function advance() {
  sessionStorage.setItem(KEY, String(currentStep() + 1));
}

export const finish = () => sessionStorage.removeItem(KEY);
```

## Edge cases

- It starts empty on every launch and is never written to disk.
- It has the same 5 MiB quota and string conversion as `localStorage`.
- Components in an `<SkWindow>` run in the same runtime as the main window and see the same `sessionStorage`.

## Related

- [localStorage](local-storage.md)
