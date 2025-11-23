<script setup lang="ts">
const content = [
  {
    title: "Clean Code",
    description: "Write maintainable, scalable, and efficient code following best practices",
    icon: "material-symbols:code-off",
  },
  {
    title: "Creative Design",
    description: "Create visually appealing and user-friendly interfaces",
    icon: "mingcute:paint-brush-ai-line",
  },
  {
    title: "Performance",
    description: "Optimizing applications for speed, accessibility, and user experience",
    icon: "eos-icons:performance",
  },
];
const exp = new Date().getFullYear() - new Date("2021").getFullYear();
</script>

<template>
  <div class="flex flex-col gap-4 py-16 px-6">
    <MainTitle title="About Me" />
    <div class="flex gap-6 mt-8">
      <div class="w-1/2 flex flex-col gap-6 pr-4">
        <p class="text-lg text-justify">
          <span class="ml-4">
            I am a seasoned Frontend Engineer with over {{ exp }} years of professional experience dedicated to crafting exceptional web applications.
          </span>
          My passion lies in translating complex requirements into highly responsive, accessible, and user-centric interfaces that scale.
        </p>
        <p class="text-lg text-justify">
          <span class="ml-4">
            My core expertise is anchored in modern web development, utilizing HTML5, CSS3, JavaScript, and TypeScript to build robust applications.</span>
          I possess deep proficiency across leading JavaScript frameworks, including Vue (with Nuxt.js for server-side rendering), React (leveraging Next.js), and Svelte. My engineering focus is dedicated to constructing web solutions that are inherently scalable, offer high performance, and prioritize accessibility (A11y) standards for all users.
        </p>
      </div>
      <div class="flex-1 h-96 rounded-xl shadow-[0px_-1px_19px_5px_rgba(59,_130,_246,_0.5)] bg-gradient-to-tl from-blue-400 to-indigo-600">
        Experience: {{ exp }}+
      </div>
    </div>

    <div class="flex gap-6 mt-8">
      <template v-for="(item, index) in content" :key="index">
        <UCard class="hover:shadow-[0px_-1px_19px_5px_rgba(59,_130,_246,_0.5)] transition-all duration-500 w-1/3">
          <div class="flex flex-col gap-2">
            <div class="flex rounded-lg size-16 bg-gradient-to-tl from-blue-400 to-indigo-600 items-center justify-center">
              <Icon :name="item.icon" class="size-8" />
            </div>
            <p class="text-2xl font-bold mt-2">
              {{ item.title }}
            </p>
            <p class="text-slate-200">
              {{ item.description }}
            </p>
          </div>
        </UCard>
      </template>
    </div>
  </div>
</template>
