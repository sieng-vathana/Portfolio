<template>
  <h2 class="mb-5 text-[15px] font-normal">
    <span class="text-term-green" aria-hidden="true">$ </span>
    <span aria-hidden="true">{{ command }}</span>
    <span class="sr-only">{{ title }}</span>
    <span class="ml-3 text-term-muted" aria-hidden="true"># {{ title }}</span>
  </h2>
</template>

<script setup>
defineProps({
  command: { type: String, required: true },
  title: { type: String, required: true },
});
</script>
