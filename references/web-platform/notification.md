# Notification

> Shows a system notification.

Source: https://skathi.land/web-platform/notification/

- Kind: Interface (System integration)
- Status in Skathi: Deprecated
- Platforms: Windows: deprecated, macOS: deprecated, Linux: deprecated
- MDN: https://developer.mozilla.org/docs/Web/API/Notification

## Edge cases

- `Notification.permission` is always `"denied"`, and `Notification.requestPermission()` resolves `"denied"`, calling a callback argument with it too.
- `new Notification(title)` shows nothing and logs an advisory once. Without a title it throws a `TypeError`.
