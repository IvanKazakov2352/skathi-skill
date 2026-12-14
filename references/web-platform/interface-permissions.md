# Permissions

Source: https://skathi.land/web-platform/interface-permissions/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/permissions.rs)

## Syntax

```ts
interface Permissions {
    query(permissionDesc: {
        name: string;
    }): Promise<PermissionStatus>;
}
```
