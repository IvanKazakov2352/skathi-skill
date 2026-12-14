# App APIs

> The desktop APIs a browser does not have — tray, global hotkeys, haptics, storage folder, shell, permissions, screen capture, locale, launch, embedding and devtools — with platform support and examples.

Source: https://skathi.land/app-api/

The objects an app imports from `skathi:app` for what the web platform cannot do: a tray
icon, system-wide hotkeys, tactile feedback, where its data lives, opening files and links, permissions, screen capture
sources, its language, how it was launched, the program that embeds it, and its devtools. The main
window is in the [Window API](window-api.md); web standards are in [Web platform coverage](web-platform.md).

Every entry has its own page: the signature, the support on Windows, macOS and Linux, the release it
arrived in, examples, and what throws or prints an advisory.

## Import

They do not depend on the framework. Import them from [`skathi:app`](std.md) in a Vue or a Svelte app:

```ts
import { appLaunch, appTray } from "skathi:app";
```

`skathi:app` is where they live. Importing them from `@skathi-native/runtime` or
`@skathi-native/runtime/svelte` still works but is deprecated.

Unlike `appWindow`, none of them is reactive in Vue or Svelte. Keep what a template shows in a `ref`
or `$state`, and update it from the API's event or after the call. Register listeners in `onMounted` and
remove them in `onUnmounted` in Vue; in Svelte, return the unsubscribe function from `$effect`.

## Errors and advisories

- A wrong argument throws a `TypeError` that says what is wrong. A method that returns a promise rejects
  with it instead of throwing.
- A feature the platform lacks throws or rejects with an `Error` named `NotSupportedError`, or reads as
  `available: false` or `"unsupported"`, as each entry says.
- A host built without the native part of an object (an embedder can leave features out) still has the
  object, so importing it never fails: it reads as empty or `unsupported`, and a call that cannot work
  throws or rejects with the reason.

## Platforms at a glance

| Object                                        | Windows                       | macOS                                | Linux                          |
| --------------------------------------------- | ----------------------------- | ------------------------------------ | ------------------------------ |
| [`appTray`](app-api/app-tray.md)               | Yes                           | Yes                                  | No                             |
| [`appHotkeys`](app-api/app-hotkeys.md)         | Yes                           | Yes, with Accessibility access       | No                             |
| [`appHaptics`](app-api/app-haptics.md)         | Haptic mouse, trackpad or pen | Force Touch trackpad                 | No                             |
| [`appStorage`](app-api/app-storage.md)         | Yes                           | Yes                                  | Yes                            |
| [`appShell`](app-api/app-shell.md)             | Yes                           | Yes                                  | Yes                            |
| [`appFiles`](app-api/app-files.md)             | Yes                           | Yes                                  | Yes                            |
| [`appPermissions`](app-api/app-permissions.md) | Yes                           | Microphone, camera, screen recording | Microphone                     |
| [`appCapture`](app-api/app-capture.md)         | Yes                           | Yes                                  | No                             |
| [`appLocale`](app-api/app-locale.md)           | Yes                           | Yes                                  | Yes                            |
| [`appLaunch`](app-api/app-launch.md)           | Yes                           | Yes                                  | Yes, no custom URL schemes yet |
| [`appHost`](app-api/app-host.md)               | When embedded                 | When embedded                        | When embedded                  |
| [`appDevtools`](app-api/app-devtools.md)       | Yes                           | Yes                                  | Yes                            |

The table is for the desktop edition. The [iot edition](guides/editions.md) has no tray, global hotkeys, notifications or screen capture: `appTray`, `appHotkeys`, `appNotifications` and `appCapture` are there and report that they are unavailable.

## Tray

`appTray` puts one icon in the Windows notification area or the macOS menu bar, with a tooltip, a menu and a click handler; each `set()` replaces the whole model. Linux has no tray: `available` is `false`. See [Closing and running in the background](guides/closing-and-background.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appTray`](app-api/app-tray.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`. |
| [`appTray.available`](app-api/tray-available.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appTray.set()`](app-api/tray-set.md) | Partial | Windows, macOS | 0.2.0 | A `TypeError` names what is wrong: an option of the wrong type, an empty or over-long label, a tooltip over 127 UTF-16 units, more than 512 menu items, menus nested deeper than 8, or an icon that cannot be read. On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`. |
| [`TrayOptions.icon`](app-api/tray-icon.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`. |
| [`TrayMenuItem`](app-api/tray-menu.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`. |

## Notifications

`appNotifications` posts and withdraws desktop notifications. Use a stable ID to update a card and register a handler to receive opens, button clicks and replies.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appNotifications`](app-api/app-notifications.md) | Partial | Windows, macOS, Linux | 0.10.0 | macOS requires an application bundle. An embedder that owns the notification delegate can post passive cards. A cold launch from a button or reply can show the initial window if macOS delivers the action after the first reveal. On Windows, the Skathi MSIX toast activator can relaunch the app from Notification Center. An unpackaged app can handle clicks on a visible banner while running. On Wayland, the XDG portal can deliver images and may advertise inline reply. The direct notification service has session-scoped IDs and may expose only plain text. Linux activation requires a running app. Application-defined visual grouping is unavailable. |

## Global hotkeys

`appHotkeys` watches the keyboard and mouse system-wide, also while another app has the focus, and reports a `down` and an `up` for each binding. Keys are Windows virtual-key codes on every platform. On macOS the app needs Accessibility access; Linux has no global hotkeys.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appHotkeys`](app-api/app-hotkeys.md) | Partial | Windows, macOS | 0.2.0 | On macOS, the hooks need Accessibility access. Without it they do not start, and `status().error` says where to grant it; call `restart()` once it is granted. On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running". |
| [`appHotkeys.setBindings()`](app-api/hotkeys-set-bindings.md) | Partial | Windows, macOS | 0.2.0 | It throws a `TypeError` for a list that is not an array, more than 128 bindings, a duplicate or empty `id`, an unknown field in a binding, more than 16 buttons, a cooldown over 60000, or a button code outside the ranges in [HotkeyChord](app-api/hotkeys-chord.md). On macOS, the hooks need Accessibility access. Without it they do not start, and `status().error` says where to grant it; call `restart()` once it is granted. On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running". |
| [`HotkeyChord`](app-api/hotkeys-chord.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appHotkeys.onFired()`](app-api/hotkeys-on-fired.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running". |
| [`appHotkeys.captureOnce()`](app-api/hotkeys-capture-once.md) | Partial | Windows, macOS | 0.2.0 | On macOS, the hooks need Accessibility access. Without it they do not start, and `status().error` says where to grant it; call `restart()` once it is granted. On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running". |
| [`appHotkeys.cancelCapture()`](app-api/hotkeys-cancel-capture.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appHotkeys.status()`](app-api/hotkeys-status.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appHotkeys.requestAccessibility()`](app-api/hotkeys-request-accessibility.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running". |
| [`appHotkeys.restart()`](app-api/hotkeys-restart.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running". |

## Haptics

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appHaptics`](app-api/app-haptics.md) | Partial | Windows, macOS | 0.6.0 |  |

## Storage

`appStorage` says where `localStorage` and IndexedDB keep their data, moves them, and encrypts them at rest with the platform's key store. It also names the user's standard folders.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appStorage`](app-api/app-storage.md) | Supported | all | 0.2.0 | Encryption at rest uses the platform's key store: DPAPI for the signed-in user on Windows, a key in the login Keychain on macOS, and the Secret Service on Linux, or a key file only the user can read where no Secret Service runs. |
| [`appStorage.folder`](app-api/storage-folder.md) | Supported | all | 0.2.0 |  |
| [`appStorage.encrypted`](app-api/storage-encrypted.md) | Supported | all | 0.2.0 | Encryption at rest uses the platform's key store: DPAPI for the signed-in user on Windows, a key in the login Keychain on macOS, and the Secret Service on Linux, or a key file only the user can read where no Secret Service runs. |
| [`appStorage.getUserFolder()`](app-api/storage-get-user-folder.md) | Supported | all | 0.2.0 |  |
| [`appStorage.setStorageFolder()`](app-api/storage-set-storage-folder.md) | Supported | all | 0.2.0 | Encryption at rest uses the platform's key store: DPAPI for the signed-in user on Windows, a key in the login Keychain on macOS, and the Secret Service on Linux, or a key file only the user can read where no Secret Service runs. |
| [`appStorage.info()`](app-api/storage-info.md) | Supported | all | 0.2.0 |  |
| [`appStorage.flush()`](app-api/storage-flush.md) | Supported | all | 0.2.0 |  |

## Shell

`appShell` hands URLs and files to the system: open with the default app, reveal in the file manager, move to the trash. Every call returns a promise and rejects with an `Error` that has a Node-style `code`. Windows, macOS and Linux.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appShell`](app-api/app-shell.md) | Supported | all | 0.2.0; macOS 0.9.0 | On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`. |
| [`appShell.openExternal()`](app-api/shell-open-external.md) | Supported | all | 0.2.0; macOS 0.9.0 | On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`. |
| [`appShell.openPath()`](app-api/shell-open-path.md) | Supported | all | 0.2.0; macOS 0.9.0 | On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`. |
| [`appShell.showItemInFolder()`](app-api/shell-show-item-in-folder.md) | Supported | all | 0.2.0; macOS 0.9.0 | On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`. |
| [`appShell.trashItem()`](app-api/shell-trash-item.md) | Supported | all | 0.2.0; macOS 0.9.0 | On Linux, the calls run the freedesktop tools and wait for them: `xdg-open`, the file manager's D-Bus interface and `gio trash`. A missing tool rejects with `NotSupportedError` (`ENOSYS`), one that fails with `OperationError`. |
| [`AppDesktopError`](app-api/app-desktop-error.md) | Supported | all | 0.2.0 |  |

## Files

`appFiles` gives the disk path behind a `File`, a directory entry or a file system handle the host made, for code that needs the path rather than the bytes.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appFiles`](app-api/app-files.md) | Supported | all | 0.6.0 |  |

## Permissions

`appPermissions` is `navigator.permissions` with a standalone `request()` and a fourth state, `unsupported`, for a permission the platform has no switch for. On Windows, Skathi asks for the microphone with its own dialog, since the system never asks a desktop app.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appPermissions`](app-api/app-permissions.md) | Partial | Windows, macOS, Linux | 0.2.0 | macOS reports states for the microphone, camera, screen recording and notifications in an app bundle. Linux reports a microphone state and returns `unsupported` for the other permissions. |
| [`appPermissions.query()`](app-api/permissions-query.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`appPermissions.list()`](app-api/permissions-list.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`appPermissions.request()`](app-api/permissions-request.md) | Partial | Windows, macOS, Linux | 0.2.0 |  |
| [`appPermissions change event`](app-api/permissions-change.md) | Partial | Windows, macOS, Linux | 0.2.0 | On Linux, it never fires: no state changes while the app runs. |
| [`appPermissions.names / platform`](app-api/permissions-names.md) | Supported | all | 0.2.0 |  |

## Screen capture

`appCapture` lists screens and windows with thumbnails for a screen-share picker, and reads and requests the microphone, camera and screen capture permissions under capture names. Windows and macOS.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appCapture`](app-api/app-capture.md) | Partial | Windows, macOS | 0.2.0 | On Linux, `getSources()` rejects with `NotSupportedError`; the microphone reads `granted`, the camera and screen capture `unsupported`. |
| [`appCapture.getSources()`](app-api/capture-get-sources.md) | Partial | Windows, macOS | 0.2.0 | On Linux, it rejects with an `Error` named `NotSupportedError`. |
| [`appCapture.setPendingSource()`](app-api/capture-set-pending-source.md) | Partial | all | 0.2.0 | Skathi has no `getDisplayMedia()` of its own yet. The stored choice is read by an implementation that a program embedding Skathi provides. |
| [`appCapture.permission()`](app-api/capture-permission.md) | Partial | Windows, macOS | 0.2.0 | On Linux, the microphone is `granted` (the desktop does not gate it), the camera and screen capture `unsupported`. |
| [`appCapture.requestPermission()`](app-api/capture-request-permission.md) | Partial | Windows, macOS | 0.2.0 |  |
| [`appCapture.permissionHint()`](app-api/capture-permission-hint.md) | Partial | Windows, macOS | 0.2.0 |  |

## Locale

`appLocale` chooses the language of the SDK's own dialogs and of the app's strings, and looks up text with `{name}` placeholders. It is not reactive: keep the language in your own reactive state.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appLocale`](app-api/app-locale.md) | Supported | all | 0.2.0 |  |
| [`appLocale.define()`](app-api/locale-define.md) | Supported | all | 0.2.0 |  |
| [`appLocale.t()`](app-api/locale-t.md) | Supported | all | 0.2.0 |  |
| [`appLocale.language`](app-api/locale-language.md) | Supported | all | 0.2.0 |  |
| [`appLocale.resolved / available`](app-api/locale-resolved.md) | Supported | all | 0.2.0 |  |

## Launch

`appLaunch` is what a browser's `launchQueue` cannot say: the raw command line, the working folder, the single-instance lock, deep links and custom URL schemes, and a `launch` event when the app is started again. Arguments and URLs are untrusted input.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appLaunch`](app-api/app-launch.md) | Supported | all | 0.2.0 |  |
| [`appLaunch.argv / cwd / paths`](app-api/launch-argv.md) | Supported | all | 0.2.0 |  |
| [`appLaunch.url`](app-api/launch-url.md) | Partial | Windows, macOS | 0.2.0 | On Linux, no scheme is registered. |
| [`appLaunch.singleInstance`](app-api/launch-single-instance.md) | Supported | all | 0.2.0; macOS 0.3.0 |  |
| [`appLaunch launch event`](app-api/launch-event.md) | Supported | all | 0.2.0; macOS 0.3.0 | Fires for a second launch only with `"singleInstance": true`: otherwise each launch is its own process. On macOS files and links the system opens the app with arrive without it, since macOS keeps one instance of a bundle. |
| [`appLaunch.registerProtocol()`](app-api/launch-register-protocol.md) | Partial | Windows | 0.2.0 | On macOS and Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet. |
| [`appLaunch.unregisterProtocol()`](app-api/launch-unregister-protocol.md) | Partial | Windows | 0.2.0 | On macOS and Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet. |
| [`appLaunch.isProtocolRegistered()`](app-api/launch-is-protocol-registered.md) | Partial | Windows | 0.2.0 | On macOS and Linux, `registerProtocol()` throws an `Error` named `NotSupportedError`, and the other two return `false`: not implemented yet. |

## Embedding

`appHost` is the app's side of a program that runs Skathi as a library (`sk_app::embed`): call its functions, receive its events. In a standalone app it is inert, with `available` set to `false`.

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`import … from "native:<name>"`](app-api/native-modules.md) | Supported | all | 0.4.0 |  |
| [`appHost`](app-api/app-host.md) | Deprecated | all |  | Import the program's [native modules](embedding/native-modules.md): `import { search, on } from "native:notes"`, from a `#[skathi::module]` in Rust. Functions return their value, tasks a promise, events are typed, and `sk types` writes the declarations. |
| [`appHost.call()`](app-api/host-call.md) | Deprecated | all |  | Import the program's [native modules](embedding/native-modules.md): `import { search, on } from "native:notes"`, from a `#[skathi::module]` in Rust. Functions return their value, tasks a promise, events are typed, and `sk types` writes the declarations. |
| [`appHost.on() / off()`](app-api/host-on.md) | Deprecated | all |  | Import the program's [native modules](embedding/native-modules.md): `import { search, on } from "native:notes"`, from a `#[skathi::module]` in Rust. Functions return their value, tasks a promise, events are typed, and `sk types` writes the declarations. |
| [`appHost.available / functions`](app-api/host-available.md) | Supported | all | 0.2.0 |  |

## Devtools

`appDevtools` turns the devtools listener off and on at run time and opens the inspector from code. It exists in every build; without devtools it answers `false`. See [Devtools](devtools/overview.md).

| Name | Status | Platforms | Since | Notes |
| --- | --- | --- | --- | --- |
| [`appDevtools`](app-api/app-devtools.md) | Supported | all | 0.2.0 | In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check. |
| [`appDevtools.enable() / disable()`](app-api/devtools-enable.md) | Supported | all | 0.2.0 | In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check. |
| [`appDevtools.open()`](app-api/devtools-open.md) | Supported | all | 0.2.0 | In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check. |
| [`appDevtools.info()`](app-api/devtools-info.md) | Supported | all | 0.2.0 | In a build without devtools (`sk publish` without `"publishDevtools": true`), `available` is `false`, `isEnabled()` and `open()` return `false`, and `enable()` returns `false` with an advisory. Code that calls them needs no check. |
| [`appDevtools.onChange()`](app-api/devtools-on-change.md) | Supported | all | 0.2.0 |  |
