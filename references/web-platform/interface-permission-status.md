# PermissionStatus

Source: https://skathi.land/web-platform/interface-permission-status/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/permissions.rs)

## Syntax

```ts
interface PermissionStatus extends EventTarget {
    readonly name: string;
    /** The three-word WEB projection: `"unsupported"` reads as `"denied"`. */
    readonly state: PermissionState;
    onchange: ((ev: Event) => unknown) | null;
}
```
