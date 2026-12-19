
<script setup lang="ts">
import {
    Card,
    CardDescription,
    CardHeader,
    CardTitle,
} from "@/components/ui/card";
import { computed, ref, onMounted, onUnmounted } from "vue";

import { useI18n } from "vue-i18n";


interface ServiceProps {
    title: string;
    description: string;
}

const { tm } = useI18n();

const serviceList = computed(
    () => tm("services.items") as ServiceProps[]
);
const servicesSection = ref<HTMLElement | null>(null);
const isVisible = ref(false);

let observer: IntersectionObserver | null = null;

onMounted(() => {
    observer = new IntersectionObserver(
        ([entry]) => {
            if (entry.isIntersecting) {
                isVisible.value = true;
                observer?.disconnect();
            }
        },
        {
            threshold: 0.2,
        }
    );

    if (servicesSection.value) {
        observer.observe(servicesSection.value);
    }
});

onUnmounted(() => {
    observer?.disconnect();
});
</script>

<template>
    <section
        id="services"
        class="container pt-12 pb-24 sm:pt-28 sm:pb-32"
        ref="servicesSection"
    >
        <h2 class="text-lg text-primary text-center mb-2 tracking-wider">
            {{ $t("services.eyebrow") }}
        </h2>

        <h2 class="text-3xl md:text-4xl text-center font-bold mb-4">
            {{ $t("services.title") }}
        </h2>

        <h3 class="md:w-1/2 mx-auto text-lg text-center text-muted-foreground mb-16">
            {{ $t("services.description") }}
        </h3>

        <div class="grid sm:grid-cols-2 lg:grid-cols-2 gap-6 w-full lg:w-[70%] mx-auto">

            <div
                v-for="({ title, description }, index) in serviceList"
                :key="title"
                class="service-card"
                :class="[
        isVisible ? 'service-visible' : 'service-hidden',
        index === 0 || index === 2 ? 'from-right' : 'from-left'
    ]"
                :style="{ transitionDelay: `${index * 150}ms` }"
            >
                <Card class="bg-muted/60 dark:bg-card h-full">
                    <CardHeader>
                        <CardTitle>{{ title }}</CardTitle>
                        <CardDescription>
                            {{ description }}
                        </CardDescription>
                    </CardHeader>
                </Card>
            </div>

        </div>
    </section>
</template>
<style scoped>
.service-card {
    transition:
        opacity 0.8s ease,
        transform 0.8s ease;
}

.service-hidden.from-left {
    opacity: 0;
    transform: translateX(-70px);
}

.service-hidden.from-right {
    opacity: 0;
    transform: translateX(70px);
}

.service-visible {
    opacity: 1;
    transform: translateX(0);
}
</style>
