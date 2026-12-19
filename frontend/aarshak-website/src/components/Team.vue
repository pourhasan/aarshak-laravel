<script setup lang="ts">
import {
    Card,
    CardContent,
    CardHeader,
    CardTitle,
} from "@/components/ui/card";

import {
    Send,
    Instagram,
    Linkedin,
    MessageCircle,
    Github
} from "lucide-vue-next";

import { useI18n } from "vue-i18n";
import { computed } from "vue";

interface TeamProps {
    firstName: string;
    lastName: string;
    positions: string[];
    socialLinks?: {
        telegram?: string;
        instagram?: string;
        linkedin?: string;
        whatsapp?: string;
        github?: string;

    };
}

const { tm } = useI18n();

const teamList = computed(
    () => tm("team.members") as TeamProps[]
);

const teamImages = [
    "https://i.pravatar.cc/250?img=58",
    "/images/team/pourhasan.jpg",
    "https://images.unsplash.com/photo-1527980965255-d3b416303d12?q=80&w=1760&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1534528741775-53994a69daeb?q=80&w=1528&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1573497019236-17f8177b81e8?q=80&w=1740&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?q=80&w=1587&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1633332755192-727a05c4013d?q=80&w=1480&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1616805765352-beedbad46b2a?q=80&w=1887&auto=format&fit=crop",
];
</script>

<template>
    <section id="team" class="container lg:w-[75%] pt-10 mt-16 pb-24 sm:pt-12 sm:pb-32">

        <div class="text-center mb-12">


            <h2 class="text-3xl  text-primary md:text-4xl font-bold mb-4">
                {{ $t("team.title") }}
            </h2>

            <h3 class="md:w-2/3 mx-auto text-xl text-muted-foreground">
                {{ $t("team.description") }}
            </h3>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-8">

            <Card
                v-for="(member, index) in teamList"
                :key="member.firstName + member.lastName"
                class="bg-muted/60 dark:bg-card flex flex-col h-full overflow-hidden group/hoverimg"
            >
                <CardHeader class="p-0 gap-0">
                    <div class="overflow-hidden">
                        <img
                            :src="teamImages[index]"
                            alt=""
                            class="w-full aspect-square object-cover saturate-0 transition-all duration-200 ease-linear group-hover/hoverimg:saturate-100 group-hover/hoverimg:scale-[1.01]"
                        />
                    </div>

                    <CardTitle class="py-6 pb-4 px-6 text-center text-lg"
                               :dir="$i18n.locale === 'fa' ? 'rtl' : 'ltr'"
                               :class="$i18n.locale === 'fa' ? 'text-right' : 'text-left'">
                        <div>{{ member.firstName }}</div>
                        <div class="text-primary">{{ member.lastName }}</div>
                    </CardTitle>
                </CardHeader>

                <CardContent
                    v-if="member.socialLinks"
                    :dir="$i18n.locale === 'fa' ? 'rtl' : 'ltr'"
                    class="mt-auto flex justify-start items-center gap-2 pt-3 pb-6"
                >
                    <!-- Positions -->
                    <!-- Positions -->
                    <div class="w-full h-[70px] px-0 flex flex-col justify-start text-muted-foreground text-base leading-6">
                        <div
                            v-for="(position, positionIndex) in member.positions"
                            :key="positionIndex"
                            :dir="$i18n.locale === 'fa' ? 'rtl' : 'ltr'"
                            :class="$i18n.locale === 'fa' ? 'text-right' : 'text-left'"
                        >
                            {{ position }}<span v-if="positionIndex < member.positions.length - 1">،</span>
                        </div>
                    </div>
                </CardContent>
                <CardContent
                    v-if="member.socialLinks"
                    class="flex justify-start items-center gap-2 pt-3 pb-6"
                    :dir="$i18n.locale === 'fa' ? 'rtl' : 'ltr'"
                >
                    <a
                        v-if="member.socialLinks.instagram"
                        :href="member.socialLinks.instagram"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="text-muted-foreground hover:text-primary transition-colors"
                    >
                        <Instagram :size="16" />
                    </a>


                    <a
                        v-if="member.socialLinks.linkedin"
                        :href="member.socialLinks.linkedin"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="text-muted-foreground hover:text-primary transition-colors"
                    >
                        <Linkedin :size="16" />
                    </a>

                    <a
                        v-if="member.socialLinks.telegram"
                        :href="member.socialLinks.telegram"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="text-muted-foreground hover:text-primary transition-colors"
                    >
                        <Send :size="16" />
                    </a>

                    <a
                        v-if="member.socialLinks.whatsapp"
                        :href="member.socialLinks.whatsapp"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="text-muted-foreground hover:text-primary transition-colors"
                    >
                        <MessageCircle :size="16" />
                    </a>
                    <a
                        v-if="member.socialLinks.github"
                        :href="member.socialLinks.github"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="text-muted-foreground hover:text-primary transition-colors"
                    >
                        <Github :size="16" />
                    </a>
                </CardContent>
            </Card>

        </div>
    </section>
</template>
