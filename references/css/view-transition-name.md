# view-transition-name

> Gives an element its own snapshot group in a view transition.

Source: https://skathi.land/css/view-transition-name/

- Kind: Property (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/view-transition-name

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `card` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Move task rows to their new order

Each row needs a name of its own; the group then animates the row from its old position to its new one.

```vue
<script setup lang="ts">
import { nextTick, ref } from "vue";

const tasks = ref([
  { id: "a1", title: "Review pull request", done: false },
  { id: "b2", title: "Update changelog", done: false },
]);

function toggleDone(id: string) {
  document.startViewTransition(async () => {
    const task = tasks.value.find((t) => t.id === id)!;
    task.done = !task.done;
    tasks.value.sort((a, b) => Number(a.done) - Number(b.done));
    await nextTick();
  });
}
</script>

<template>
  <ul class="tasks">
    <li v-for="task in tasks" :key="task.id" :style="{ viewTransitionName: 'task-' + task.id }" @click="toggleDone(task.id)">
      {{ task.title }}
    </li>
  </ul>
</template>
```

## Edge cases

- Two rendered elements with the same name skip the transition: `ready` rejects with `InvalidStateError` ("Unexpected duplicate view-transition-name") and the update still runs.
- An element with `display: none`, or inside one, is not captured, so one name can move from a hidden element to a shown one between the two states.
- The root element is captured as `root` unless you give it `view-transition-name: none`.
- `auto` names an element by its `id` attribute, or by a generated name when it has none; `match-element` always generates one per element.

## Limitations

- Same-document view transitions only.

## Related

- [View transitions](feature-view-transitions.md)
- [::view-transition](pseudo-view-transition.md)
- [view-transition-class](view-transition-class.md)
