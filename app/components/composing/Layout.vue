<script setup lang="ts">
import { cn } from "~/lib/utils";
import type { ComposingProps } from "~/components/composing/index";

const props = withDefaults(defineProps<ComposingProps>(), {
  name: "default",
});
</script>

<template>
  <div
    :data-layout-name="name"
    :class="cn('', props.class)"
  >
    <slot />
  </div>
</template>
