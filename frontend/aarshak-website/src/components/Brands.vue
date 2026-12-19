<script setup lang="ts">
import { Marquee } from "@selemondev/vue3-marquee";
import "@selemondev/vue3-marquee/dist/style.css";



import { useI18n } from "vue-i18n";

import { computed } from "vue";

const { tm } = useI18n();

const brands = computed(() => {
    const names = tm("brands.items") as string[];

    const icons = [
        "pipe8.png",
        "tee1.png",
        "y-branch.png",
        "elbow.png",
        "reducer.png",
        "cross.png",
        "pipe.png",
        "pipe1.png",
        "pipe2.png",
        "pipe3.png",
        "pipe4.png",
        "pipe5.png",
        "pipe6.png",
        "tubes.png",
        "cap.png",
        "clamp.png",
        "fire-hose.png",
        "glue.png",
        "liquid-glue.png"
    ];

    return names.map((name, index) => ({
        name,
        icon: icons[index % icons.length],
    }));
});

</script>

<template>
    <section
        id="brands"
        class="mt-16 w-[86%] max-w-full overflow-hidden mx-auto pb-24 sm:pb-32"
        :dir=" 'ltr'"
    >
      <h2
          class="mb-8 text-center text-2xl font-extrabold tracking-[0.12em]
  bg-gradient-to-r from-[#F9E3A5] via-[#D6A64F] via-45% to-[#80501E]
  bg-clip-text text-transparent md:text-3xl"
      >
          {{ $t("brands.title") }}
      </h2>

      <div
          class="mx-auto -mt-4 mb-8 h-[2px] w-full bg-gradient-to-r from-transparent via-[#D49A32] via-50% to-transparent"      />

    <div class="mx-auto">
        <Marquee
            class="mt-12 gap-[3rem]"
            :pauseOnHover="true"
            :fade="true"
            :reverse="true"
            :numberOfCopies="3"
            innerClassName="gap-[3rem]"
        >
          <div
              v-for="{ name, icon } in brands"
              :key="name"
              class="flex w-fit shrink-0 items-center gap-2 whitespace-nowrap px-5 py-2 "
          >
              <div
                  role="img"
                  :aria-label="name"
                  :style="{
        maskImage: `url(/icons/brands/${icon})`,
        WebkitMaskImage: `url(/icons/brands/${icon})`,
    }"
                  class="size-10 shrink-0 bg-black dark:bg-[#F3EFE7]
           [mask-repeat:no-repeat]
           [mask-position:center]
           [mask-size:contain]"
              />


              <span class="text-lg font-medium tracking-wide text-[#142B32] dark:!text-[#F3EFE7] md:text-xl">
    {{ name }}
  </span>
          </div>
      </Marquee>
    </div>
  </section>
</template>
