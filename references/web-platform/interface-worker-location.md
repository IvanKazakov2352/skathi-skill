# WorkerLocation

Source: https://skathi.land/web-platform/interface-worker-location/

- Kind: Type (Native interfaces)
- Status in Skathi: Declared in SDK
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/worker/scope.rs)

## Syntax

```ts
// A worker's global. Nothing here is a global of the app's window: a worker file types its `self`
// with `declare const self: DedicatedWorkerGlobalScope;`.
interface WorkerLocation {
    readonly href: string;
    readonly origin: string;
    readonly protocol: string;
    readonly host: string;
    readonly hostname: string;
    readonly port: string;
    readonly pathname: string;
    readonly search: string;
    readonly hash: string;
    toString(): string;
}
```
