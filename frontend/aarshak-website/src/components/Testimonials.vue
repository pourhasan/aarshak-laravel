
<script setup lang="ts">
import { computed } from "vue";
import { useI18n } from "vue-i18n";

import {
    Avatar,
    AvatarFallback,
    AvatarImage,
} from "@/components/ui/avatar";

import {
    Card,
    CardContent,
    CardDescription,
    CardHeader,
    CardTitle,
} from "@/components/ui/card";

import {
    Carousel,
    CarouselContent,
    CarouselItem,
    CarouselNext,
    CarouselPrevious,
} from "@/components/ui/carousel";

import { Star } from "lucide-vue-next";

interface ReviewProps {
    name: string;
    userName: string;
    comment: string;
    rating: number;
    image?: string;
}

const { tm, t, locale } = useI18n();

const reviewList = computed(
    () => tm("reviews") as ReviewProps[]
);
console.log("Reviews:", reviewList.value);
console.log("Reviews count:", reviewList.value.length);
</script>

<template>
    <section
        id="testimonials"
        class="container py-24 sm:py-10"

    >
        <!-- Section Heading -->
        <div class="text-center mb-8">
            <h2
                class="text-lg text-primary text-center mb-2 tracking-wider"
            >
                {{ t("testimonials.eyebrow") }}
            </h2>

            <h2
                class="text-3xl md:text-4xl text-center font-bold mb-4"
            >
                {{ t("testimonials.title") }}
            </h2>
        </div>

        <!-- Reviews Carousel -->
        <Carousel
            :key="locale"
            :opts="{
                align: 'start',
                loop: true,
                slidesToScroll: 1,
                direction: locale === 'fa' ? 'rtl' : 'ltr',
              }"
            class="relative w-[80%] sm:w-[90%] lg:max-w-screen-xl mx-auto"
        >
            <CarouselContent>
                <CarouselItem
                    v-for="review in reviewList"
                    :key="review.name"
                    class="md:basis-1/2 lg:basis-1/3"
                >
                    <Card
                        class="h-full bg-muted/50 dark:bg-card flex flex-col justify-between"
                    >
                        <CardContent class="pt-6">
                            <!-- Rating -->
                            <div class="flex gap-1 pb-6">
                                <Star
                                    v-for="star in 5"
                                    :key="star"
                                    class="size-4"
                                    :class="
                    star <= review.rating
                      ? 'fill-primary text-primary'
                      : 'text-muted-foreground'
                  "
                                />
                            </div>

                            <!-- Comment -->
                            <p class="text-sm leading-7 text-muted-foreground">
                                {{ review.comment }}
                            </p>
                        </CardContent>

                        <!-- Customer Information -->
                        <CardHeader class="mt-4">
                            <div class="flex flex-row items-center gap-4">
                                <Avatar class="-mt-8">
                                    <AvatarImage
                                        v-if="review.image"
                                        :src="review.image"
                                        :alt="review.name"
                                        class="object-cover"
                                    />
                                    <AvatarFallback>
                                        {{ review.name.charAt(0) }}
                                    </AvatarFallback>
                                </Avatar>

                                <div class="flex flex-col  -mt-8">
                                    <CardTitle class="text-base">
                                        {{ review.name }}
                                    </CardTitle>

                                    <CardDescription>
                                        {{ review.userName }}
                                    </CardDescription>
                                </div>
                            </div>
                        </CardHeader>
                    </Card>
                </CarouselItem>
            </CarouselContent>

            <CarouselPrevious />
            <CarouselNext />
        </Carousel>
    </section>
</template>
