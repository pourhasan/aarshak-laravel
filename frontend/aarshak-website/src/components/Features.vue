<script setup lang="ts">
import { useI18n } from "vue-i18n";
import { computed } from "vue";
import {
    PackageSearch,
    Wallet,
    ClipboardCheck,
    Truck,
    BadgeDollarSign,
    Headset,
    FileChartColumn,
    MessagesSquare,
    RefreshCcw,
} from "lucide-vue-next";

const { tm } = useI18n();

interface FeaturesProps {
    icon: string;
    title: string;
    description: string;
}

const featureList = computed(
    () => tm("features.items") as FeaturesProps[]
);

const iconMap: Record<string, any> = {
    packageSearch: PackageSearch,
    wallet: Wallet,
    clipboardCheck: ClipboardCheck,
    truck: Truck,
    badgeDollarSign: BadgeDollarSign,
    headset: Headset,
    fileChartColumn: FileChartColumn,
    messagesSquare: MessagesSquare,
    refreshCcw: RefreshCcw,
};
</script>

<template>
    <section
        id="features"
        class="w-full py-24 sm:py-32"
    >
        <div class="mx-auto w-full max-w-screen-xl px-10 lg:px-20">
          <h2 class="text-lg text-primary text-center mb-2 tracking-wider">
              {{ $t("features.eyebrow") }}
          </h2>

          <h2 class="text-3xl md:text-4xl text-center font-bold mb-4">
              {{ $t("features.title") }}
          </h2>

          <h3 class="md:w-2/3 mx-auto text-lg text-center text-muted-foreground mb-16">
              {{ $t("features.description") }}
          </h3>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-x-8 gap-y-16" dir="ltr">
            <div
                v-for="{ icon, title, description } in featureList"
                :key="title" class="px-0 text-center"
            >
                <Card class="h-full bg-background border-0 shadow-none">
                    <CardHeader class="flex flex-col items-center text-center">
                        <div
                            class="bg-primary/20 p-2 rounded-full ring-8 ring-primary/10 mb-4"
                        >
                            <component
                                :is="iconMap[icon]"
                                class="size-6 text-primary"
                            />
                        </div>

                        <CardTitle class="mb-3 text-lg">
                            {{ title }}
                        </CardTitle>
                    </CardHeader>

                    <CardContent class="text-muted-foreground text-center text-sm">
                        {{ description }}
                    </CardContent>
                </Card>
            </div>
        </div>
     </div>
  </section>
</template>

<style lang="less" scoped></style>
