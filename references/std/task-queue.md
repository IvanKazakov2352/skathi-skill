# TaskQueue

> Run a batch of tasks with a fixed limit on how many can be in progress.

Source: https://skathi.land/std/task-queue/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.10.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { TaskQueue } from "skathi:time";

class TaskQueue {
  constructor(options: { concurrency: number; });
  /** Aborting rejects this call immediately. A running task keeps its slot until it settles. */
  run<T>(task: (signal: AbortSignal) => T | PromiseLike<T>, signal?: AbortSignal): Promise<T>;
}
```

## Behavior

- Tasks start in submission order on the event loop. Each call resolves with its task's value or rejects with its error. A synchronous throw also releases the slot for the next task.
- Pass the same signal to several calls to cancel a batch. Each call rejects with the signal's reason when aborted. The queue skips cancelled tasks that are waiting. A running callback receives the signal and keeps its slot until its work settles.
- The constructor requires a positive safe integer for `concurrency`. A fractional, zero or negative limit throws a `RangeError`.

## Examples

### Load up to four previews at once

```ts
import { TaskQueue } from "skathi:time";

const previews = new TaskQueue({ concurrency: 4 });
export function loadPreviews(urls: string[], signal: AbortSignal): Promise<Blob[]> {
  return Promise.all(urls.map(url => previews.run(async stop => {
    const response = await fetch(url, { signal: stop });
    return response.blob();
  }, signal)));
}
```

## Related

- [RateLimiter](rate-limiter.md)
- [Deadline](deadline.md)
- [RetryPolicy](retry-policy.md)
