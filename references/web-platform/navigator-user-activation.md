# navigator.userActivation

> Reports whether the user has interacted with the page.

Source: https://skathi.land/web-platform/navigator-user-activation/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/userActivation

## Syntax

```ts
readonly navigator.userActivation: UserActivation
```

## Examples

### Ask for a second click when the gesture has expired

```ts
async function shareReport(report: File) {
  if (!navigator.userActivation.isActive) {
    showToast("Click Share again to open the share sheet");
    return;
  }
  await navigator.share({ files: [report] });
}
```

## Edge cases

- `isActive` is `true` for 5 seconds after a key press, mouse press or click from the system. Escape and modifier keys alone do not count.
- `el.click()` and `dispatchEvent` never activate.
- Opening the color picker of an `<input type=color>` uses up the activation.
- `hasBeenActive` stays `true` after the first activation.
