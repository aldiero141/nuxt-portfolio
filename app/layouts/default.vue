<script setup lang="ts">
useHead({
  title: "Aldo Aldiero - Portfolio",
  meta: [
    { charset: "utf-8" },
    { name: "viewport", content: "width=device-width, initial-scale=1" },
    { name: "description", content: "Aldo Aldiero - Portfolio" },
    { name: "format-detection", content: "telephone=no" },
  ],
});
</script>

<template>
  <div class="w-full h-full min-h-screen flex flex-col">
    <AppHeader />
    <div class="flex-1 h-full min-h-[calc(100vh-10rem)] p-6 max-w-7xl mx-auto">
      <slot />
    </div>
    <AppFooter />
  </div>
</template>
