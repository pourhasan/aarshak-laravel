<script setup lang="ts">
import { useColorMode } from "@vueuse/core";
const mode = useColorMode();
import { Button } from "@/components/ui/button";
import { useI18n } from "vue-i18n";
import { UserRound } from "lucide-vue-next";
import { BookOpen } from "lucide-vue-next";
import {
    Handshake,
    Package,
    CalendarDays,
    FileText,
} from "lucide-vue-next";

const { locale } = useI18n();
</script>


<template>
    <section class="container">
        <div class="mx-auto flex min-h-[650px] max-w-screen-xl items-center px-6 pt-20 pb-24">

            <div
                class="w-full max-w-3xl space-y-7"
                :class="locale === 'fa' ? 'ml-auto text-right' : 'mr-auto text-left'"
            >

                <div
                    class="flex w-full items-center gap-3"
                    :dir="locale === 'fa' ? 'rtl' : 'ltr'"
                >
                    <!-- خط کوتاه قبل از عنوان -->
                    <span class="h-[4px] w-6 shrink-0 bg-[#BE9553]"></span>

                    <!-- عنوان -->
                    <h1
                        class="shrink-0 text-sm font-medium tracking-wide md:text-base"
                        :class="mode === 'light' ? 'text-[#142B32]' : 'text-white/90'"
                    >
                        {{ $t("hero.title") }}
                    </h1>

                    <!-- خط بلند و محوشونده بعد از عنوان -->
                    <span
                        class="h-[4px] flex-1"
                        :class="locale === 'fa'
      ? 'bg-gradient-to-l from-[#BE9553]/70 to-transparent'
      : 'bg-gradient-to-r from-[#BE9553]/70 to-transparent'"
                    ></span>
                </div>

                <h2
                    class="flex flex-col gap-5 text-xl font-bold leading-relaxed md:gap-5 md:text-2xl lg:text-3xl"
                    :class="mode === 'light' ? 'text-[#142B32]' : 'text-white'"
                >
                    <span>{{ $t("hero.slogan.line1") }}</span>
                    <span>{{ $t("hero.slogan.line2") }}</span>
                </h2>

                <p
                    class="max-w-2xl text-sm font-normal leading-8 md:text-lg md:leading-8"
                    :class="mode === 'light' ? 'text-[#142B32]/80' : 'text-white/70'"
                >
                  <span class="block">
                    {{ $t("hero.description.line1") }}
                  </span>
                    <span class="block">
                    {{ $t("hero.description.line2") }}
                  </span>
                </p>

                <div class="flex flex-wrap justify-start gap-4 pt-3">
                    <a
                        href="https://polymah.ir" target="_blank"
                        class="inline-flex items-center rounded-md bg-gradient-to-b from-[#E0BD82] to-[#9B713A] px-7 py-2 hover:from-[#E8C995] hover:to-[#B58A50] transition-colors"
                        :class="mode === 'light' ? 'text-[#142B32]' : 'text-white'"
                    >
                        <span class="inline-flex items-center gap-2">
                          <UserRound class="size-4" />
                          {{ $t("hero.customerPanel") }}
                        </span>
                    </a>

                    <Button
                        variant="outline"
                        class="border-[#BE9553] bg-background/50 px-7"
                        :class="mode === 'light'
        ? 'text-[#142B32] hover:bg-[#BE9553]/15 hover:text-[#142B32]'
        : 'text-white hover:bg-[#BE9553]/15 hover:text-white'"
                    >
                        <span class="inline-flex items-center gap-2">
                          <BookOpen :size="16" :stroke-width="1.8" />
                          {{ $t("hero.catalog") }}
                        </span>
                    </Button>
                </div>

                <div
                    class="relative top-6 grid w-fit max-w-full grid-cols-2 md:grid-cols-4 gap-y-5 md:gap-y-0 gap-x-2 rounded-xl border border-[#BE9553]/30 bg-[#171512]/75 backdrop-blur-sm px-3 py-4 md:px-1 md:py-2"                    :dir="locale === 'fa' ? 'rtl' : 'ltr'"
                >
                    <div class="flex items-center gap-3 border-e border-[#BE9553]/20 px-6 py-0">
                        <CalendarDays
                            class="size-5 shrink-0 text-[#BE9553]"
                            :stroke-width="2"
                        />
                        <div class="flex flex-col gap-1">
                            <span class="text-sm font-semibold text-[#D6AD70]">+10</span>
                            <span class="text-[11px] font-normal text-white/90">
                                {{ locale === 'fa' ? 'سال تجربه' : 'Years of Experience' }}
                            </span>
                        </div>
                    </div>

                    <div class="flex items-center gap-3 border-e border-[#BE9553]/20 px-6 py-0">
                        <Handshake
                            class="size-5 shrink-0 text-[#BE9553]"
                            :stroke-width="2"
                        />
                        <div class="flex flex-col gap-1">
                            <span class="text-sm font-semibold text-[#D6AD70]">+2,700</span>
                            <span class="text-[11px] font-normal text-white/90">
                                {{ locale === 'fa' ? 'مشتری فعال' : 'Satisfied Customers' }}
                            </span>
                        </div>
                    </div>

                    <div class="flex items-center gap-3 border-e border-[#BE9553]/20 px-6 py-0">
                        <Package class="size-5 shrink-0 text-[#BE9553]" :stroke-width="2" />
                        <div class="flex flex-col gap-1">
                            <span class="text-sm font-semibold text-[#D6AD70]">+3,800</span>
                            <span class="text-[11px] font-normal text-white/90">
                                {{ locale === 'fa' ? 'قلم کالا' : 'Quality Products' }}
                            </span>
                        </div>
                    </div>

                    <div class="flex items-center gap-3 px-6 py-0">
                        <FileText class="size-5 shrink-0 text-[#BE9553]" :stroke-width="2" />
                        <div class="flex flex-col gap-1">
                            <span class="text-sm font-semibold text-[#D6AD70]">+18,000</span>
                            <span class="text-[11px] font-normal text-white/90">
                                {{ locale === 'fa' ? 'فاکتور فروش' : 'Sales Invoices' }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>

        </div>

    </section>
</template>

<style scoped>
.img-shadow-animation {
  animation-name: img-shadow-animation;
  animation-iteration-count: infinite;
  animation-duration: 2s;
  animation-timing-function: linear;
  animation-direction: alternate;
}

.img-border-animation {
  animation-name: img-border-animation;
  animation-iteration-count: infinite;
  animation-duration: 2s;
  animation-timing-function: linear;
  animation-direction: alternate;
}

@keyframes img-shadow-animation {
  from {
    opacity: 0.5;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0px);
  }
}
@keyframes img-border-animation {
  from {
    @apply border-t-primary/10;
  }

  to {
    @apply border-t-primary/60;
  }
}
</style>
