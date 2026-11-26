# Tailwind CSS 3.4

> A utility-first CSS framework that generates the classes an app uses from a `tailwind.config.*` file.

Source: https://skathi.land/css/feature-tailwind-3/

- Kind: Feature (Stylesheets)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Behavior

- `sk dev` and `sk build` run it when the app has a `tailwind.config.*` file, with the app's own `tailwindcss` 3: `bun add -d tailwindcss@3`.

## Examples

### Build a hoverable list row from utilities

```vue
<script setup lang="ts">
defineProps<{ name: string; status: string }>();
</script>

<template>
  <div class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-white/10 transition-colors">
    <span class="w-8 h-8 rounded-full bg-emerald-500 shrink-0" />
    <span class="flex-1 min-w-0 truncate text-sm text-white">{{ name }}</span>
    <span class="text-xs text-white/60">{{ status }}</span>
  </div>
</template>
```

### Name a repeated utility set with @apply

A `<style>` block that uses `@apply`, `@tailwind`, `@layer` or `theme()` runs through Tailwind before it is compiled.

```vue
<template>
  <button class="pill">Archive</button>
</template>

<style scoped>
.pill {
  @apply px-3 py-1 rounded-full text-xs font-medium bg-white/10;
}
.pill:hover {
  @apply bg-white/20;
}
</style>
```

### Point Tailwind at the app's components

Saved as `tailwind.config.js` next to `sk.config.json`.

```ts
export default {
  content: ["./index.html", "./src/**/*.{vue,ts}"],
  theme: {
    extend: {
      colors: { brand: "#4f8cff" },
    },
  },
};
```

## Edge cases

- New in 0.4.0: the app installs `tailwindcss` 3 itself (`bun add -d tailwindcss@3`). With a `tailwind.config.*` and no `tailwindcss`, or a Tailwind 4, `sk dev`, `sk build` and `sk check` stop and name that command.
- The config is the nearest `tailwind.config.*` at or above the app's source folder, and its relative `content` globs resolve against the config's own folder.
- The utilities sheet loads before component `<style>` blocks, so a component rule of equal specificity wins over a utility class.

## Related

- [Tailwind CSS 4](feature-tailwind-4.md)
