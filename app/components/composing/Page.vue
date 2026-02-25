<script setup lang="ts">
import { cn } from "~/lib/utils";
import type { ComposingProps } from "~/components/composing/index";

const props = withDefaults(defineProps<ComposingProps>(), {
  name: "home",
});
</script>

<template>
  <main
    :data-page-name="name"
    :class="cn('', props.class)"
  >
    <slot />
  </main>
</template>
