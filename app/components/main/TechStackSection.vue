<script setup lang="ts">
const techStack = [
  {
    name: "HTML",
    icon: "mdi:language-html5",
  },
  {
    name: "TypeScript",
    icon: "mdi:language-typescript",
  },
  {
    name: "Vue",
    icon: "mdi:vuejs",
  },
  {
    name: "Nuxt",
    icon: "lineicons:nuxt",
  },
  {
    name: "React",
    icon: "mdi:react",
  },
  {
    name: "Next",
    icon: "tabler:brand-nextjs",
  },
  {
    name: "Tailwind CSS",
    icon: "mdi:tailwind",
  },
];
</script>

<template>
  <div class="flex flex-col gap-18 px-6 pt-4 pb-12">
    <MainTitle title="Tech Stack" />
    <UMarquee pause-on-hover>
      <template v-for="(tech, index) in techStack" :key="index">
        <UTooltip :text="tech.name">
          <Icon :name="tech.icon" class="size-20" />
        </UTooltip>
      </template>
    </UMarquee>
  </div>
</template>
