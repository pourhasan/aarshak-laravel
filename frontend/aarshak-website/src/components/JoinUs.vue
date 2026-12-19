<script setup lang="ts">
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

import {
    Building2,
    Handshake,
    PackageCheck,
    Wallet,
} from "lucide-vue-next";

import { computed } from "vue";
import { useI18n } from "vue-i18n";

const { tm } = useI18n();

const benefitList = computed(
    () => tm("benefits.items") as BenefitsProps[]
);

const iconMap = {
    building: Building2,
    meeting: Handshake,
    purchase: PackageCheck,
    commission: Wallet,
} as const;


interface BenefitsProps {
    icon: keyof typeof iconMap;
    title: string;
    description: string;
}
</script>

<template>
  <section
    id="join-us"
    class="container py-24 sm:py-10"
  >
    <div class="grid lg:grid-cols-2 place-items-center lg:gap-24">
        <div>
            <h2 class="text-lg text-primary mb-2 tracking-wider">
                {{ $t("benefits.eyebrow") }}
            </h2>

            <h2 class="text-3xl md:text-4xl font-bold mb-4">
                {{ $t("benefits.title") }}
            </h2>

            <p class="text-xl text-muted-foreground mb-8">
                {{ $t("benefits.description") }}
            </p>

            <div class="flex justify-center mt-24">
                <Button
                    class="mx-auto mb-8 md:mb-0 rounded-full px-8 py-6 text-base font-semibold
                    text-white border-0
                    bg-gradient-to-r from-[#E0BD82] to-[#9B713A]
                    hover:from-[#D6AD70] hover:to-[#805A2C]
                    shadow-md transition-all duration-300 hover:shadow-lg"
                >
                    {{ $t("benefits.button") }}
                </Button>
            </div>
        </div>


      <div class="grid lg:grid-cols-2 gap-4 w-full">
        <Card
          v-for="({ icon, title, description }, index) in benefitList"
          :key="title"
          class="bg-muted/50 dark:bg-card hover:bg-background dark:hover:bg-background transition-all delay-75 group/number"
        >
          <CardHeader>
            <div class="flex justify-between">
              <component
                class="size-8 mb-6 text-primary"
                :is="iconMap[icon]"
              />

              <span
                class="text-5xl text-muted-foreground/15 font-medium transition-all delay-75 group-hover/number:text-muted-foreground/30"
                >0{{ index + 1 }}</span
              >
            </div>

            <CardTitle>{{ title }}</CardTitle>
          </CardHeader>

          <CardContent class="text-muted-foreground">
            {{ description }}
          </CardContent>
        </Card>
      </div>
    </div>
  </section>
</template>
