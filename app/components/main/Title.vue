<script setup lang="ts">
const props = defineProps({
  title: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <div class="flex flex-col gap-6">
    <h2 class="text-5xl font-bold text-center">
      {{ props.title }}
    </h2>
    <div class="w-40 h-1 bg-gradient-to-r from-blue-400 to-indigo-600 mx-auto rounded-full" />
  </div>
</template>
