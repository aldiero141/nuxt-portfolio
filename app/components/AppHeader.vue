<script setup lang="ts">
const menu = [
  {
    name: "Home",
    href: "#",
  },
  {
    name: "About Me",
    href: "#about",
  },
  {
    name: "Logo",
    href: "#hero",
  },
  {
    name: "Projects",
    href: "#projects",
  },
  {
    name: "Contact Me",
    href: "#contact",
  },
];
</script>

<template>
  <UHeader
    class="mt-2 border border-white rounded-full fixed top-2 left-1/2 -translate-x-1/2 w-fit z-50"
    title=""
  >
    <div class="flex gap-8 items-center justify-center">
      <template v-for="(item, index) in menu" :key="index">
        <template v-if="item.name === 'Logo'">
          <NuxtImg
            src="/logo-white.png"
            class="bg-transparent"
            alt="image"
            width="40"
            height="40"
          />
        </template>
        <template v-else>
          <NuxtLink :href="item.href" class="hover:text-slate-300 transition-all duration-300">
            {{ item.name }}
          </NuxtLink>
        </template>
      </template>
    </div>

    <!-- <template #right>
      <div class="flex gap-8 items-center justify-center">
        <NuxtLink href="#">
          <UButton class="cursor-pointer text-foreground w-full min-w-25">
            Contact Me
          </UButton>
        </NuxtLink>
      </div>
    </template> -->
  </UHeader>
</template>
