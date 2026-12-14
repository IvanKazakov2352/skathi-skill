# launchQueue

> Hands an installed app the files or URLs it was launched with.

Source: https://skathi.land/web-platform/launch-queue/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Experimental on the web.
- MDN: https://developer.mozilla.org/docs/Web/API/Window/launchQueue

## Syntax

```ts
launchQueue: LaunchQueue
```

## Behavior

- Delivers the files and URLs the app was opened with.

## Examples

### Open the files and links the app was launched with

```ts
launchQueue.setConsumer(async (params) => {
  if (params.targetURL) openDeepLink(new URL(params.targetURL));
  for (const handle of params.files) {
    const file = await handle.getFile();
    openDocument(file.name, await file.text());
  }
});
```

## Edge cases

- Launches wait in a queue until `setConsumer` is called, then arrive in order. The app's own launch is one of them, with `targetURL` `null` and no files when nothing was passed.
- With a single instance, every later launch of the app reaches the running instance's consumer.
- A consumer that throws is reported with `console.error`, and the next launch still arrives.
- A new consumer replaces the old one. Anything but a function throws a `TypeError`.
- `files` holds `FileSystemFileHandle`s.
