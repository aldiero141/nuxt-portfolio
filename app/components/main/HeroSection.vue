<script setup lang="ts">
const icons: { name: string; href: string }[] = [
  {
    name: "ri:linkedin-fill",
    href: "#contact",
  },
  {
    name: "ri:github-fill",
    href: "#contact",
  },
  {
    name: "ri:mail-fill",
    href: "#contact",
  },
];
</script>

<template>
  <div class="w-full h-[calc(70vh-10rem)] flex-col gap-4 py-8 mt-16">
    <div class="flex-1 w-full h-full p-6 flex items-center justify-center gap-6">
      <div class="flex flex-col w-4/7 h-full gap-4">
        <div class="flex items-center gap-1 px-2 py-1.5 border border-primary rounded-full w-fit ">
          <div class="size-2 bg-green-500 rounded-full" />
          <p class="text-sm">
            Available for Fulltime and Freelance Projects
          </p>
        </div>
        <h1 class="text-6xl font-bold w-full">
          Design-Driven Frontend Developer
        </h1>
        <p class="text-lg">
          Turning pixels into delightful digital products with modern UI and thoughtful interactions. I'm building high quality, performant, accessible interfaces with a focus on design systems, animations, and robust frontend architecture.
        </p>
        <div class="flex gap-2">
          <template v-for="(icon, index) in icons" :key="index">
            <UButton
              :to="icon.href"
              color="primary"
              variant="solid"
              class="size-9 rounded-full cursor-pointer text-gray-50"
            >
              <Icon :name="icon.name" class="size-6" />
            </UButton>
          </template>
        </div>
      </div>
      <div class="relative flex-1 w-full h-full">
        <div class="absolute -inset-0.5 bg-gradient-to-br from-sky-500/30 via-cyan-400/20 to-violet-500/20 blur-2xl opacity-70 rounded-3xl pointer-events-none max-h-fit" />
        <div class="relative rounded-3xl border border-slate-800 bg-slate-900/80 shadow-lg shadow-sky-950/40 overflow-hidden">
          <div class="border-b border-slate-800 bg-slate-900/90 px-4 sm:px-5 py-3 flex items-center justify-between">
            <div class="flex items-center gap-1.5">
              <span class="h-2.5 w-2.5 rounded-full bg-rose-500/80" />
              <span class="h-2.5 w-2.5 rounded-full bg-amber-400/80" />
              <span class="h-2.5 w-2.5 rounded-full bg-emerald-500/80" />
            </div>
            <div class="text-xs sm:text-sm text-slate-400 truncate">
              portfolio.vue
            </div>
          </div>
          <div class="p-4 sm:p-5 space-y-2 bg-gradient-to-b from-slate-900/70 to-slate-950/90">
            <p class="font-mono text-xs sm:text-sm text-sky-300">
              <span class="text-violet-300">const</span>
              <span class="text-slate-100"> frontendDev</span>
              <span class="text-slate-400"> = </span>
              <span class="text-slate-100">{</span>
            </p>
            <div class="font-mono text-xs sm:text-sm text-slate-300 space-y-1 pl-4">
              <p>
                <span class="text-sky-300">name</span>
                <span class="text-slate-400">: </span>
                <span class="text-emerald-300">&quot;Aldo Aldiero&quot;</span><span class="text-slate-400">,</span>
              </p>
              <p>
                <span class="text-sky-300">role</span>
                <span class="text-slate-400">: </span>
                <span class="text-emerald-300">&quot;Frontend Developer&quot;</span><span class="text-slate-400">,</span>
              </p>
              <p>
                <span class="text-sky-300">stack</span>
                <span class="text-slate-400">: </span>
                <span class="text-emerald-300">[&quot;TypeScript&quot;, &quot;Vue&quot;, &quot;Nuxt&quot;, &quot;React&quot;, &quot;Next&quot;]</span><span class="text-slate-400">,</span>
              </p>
              <p>
                <span class="text-sky-300">services</span>
                <span class="text-slate-400">: </span>
                <span class="text-emerald-300">[&quot;Landing Page, Company Profile, SaaS, Dashboard, CRM, POS, E-commerce&quot;]</span>
              </p>
            </div>
            <p class="font-mono text-xs sm:text-sm text-slate-300">
              <span class="text-slate-100">}</span>
            </p>

            <div class="mt-4 grid grid-cols-2 gap-3 text-xs sm:text-sm">
              <div class="rounded-2xl border border-slate-800 bg-slate-900/80 p-3 flex flex-col gap-1">
                <div class="flex items-center justify-between">
                  <span class="text-slate-300">Core stack</span>
                  <span class="text-[0.65rem] text-slate-400">Frontend</span>
                </div>
                <p class="text-slate-400">
                  TypeScript, React, Next.js, Vue, Nuxt, Tailwind
                </p>
              </div>
              <div class="rounded-2xl border border-slate-800 bg-slate-900/80 p-3 flex flex-col gap-1">
                <div class="flex items-center justify-between">
                  <span class="text-slate-300">Recent focus</span>
                  <span class="text-[0.65rem] text-slate-400">UI Engineering</span>
                </div>
                <p class="text-slate-400">
                  Design systems, performance, accessibility, micro interaction
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
