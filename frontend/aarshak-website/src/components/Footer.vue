<script setup lang="ts">
import Separator from "./ui/separator/Separator.vue";
</script>

<template>
  <footer
    id="footer"
    class="container py-24 pb-16 sm:py-32 sm:pb-24"
  >
    <div class="p-10 bg-muted/50 dark:bg-card border rounded-2xl">
        <div
            class="grid grid-cols-2 grid-cols-[2.8fr_1fr_1fr_1fr_1fr] gap-x-12 gap-y-8"
            :dir="$i18n.locale === 'fa' ? 'rtl' : 'ltr'"
        >
            <div class="col-span-1 flex flex-col gap-5 -mt-2">
                <a href="/" class="flex self-start">
                    <img
                        src="/arshak-logo.png"
                        alt="Arshak"
                        class="w-24 h-24 object-contain"
                    />
                </a>
                <p class="text-sm leading-7 text-muted-foreground max-w-md ">
                    {{ $t("footer.description") }}
                </p>
            </div>

            <div class="flex flex-col gap-3">
                <h3 class="font-bold text-lg">
                    {{ $t("footer.quickLinksTitle") }}
                </h3>

                <a href="#join-us" class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.cooperation") }}
                </a>

                <a href="#features" class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.advantages") }}
                </a>

                <a href="#testimonials" class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.testimonials") }}
                </a>

                <a href="#team" class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.team") }}
                </a>

                <a href="#faq" class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.faq") }}
                </a>
            </div>

            <div class="flex flex-col gap-3">
                <h3 class="font-bold text-lg">
                    {{ $t("footer.contactTitle") }}
                </h3>
                <a
                    href="mailto:info@aarshak.ir"
                    dir="ltr"
                    class="text-sm opacity-70 hover:opacity-100 transition-opacity self-start"
                >
                    info@aarshak.ir
                </a>

                <a
                    href="tel:+985138888471"
                    dir="ltr"
                    class="text-sm opacity-70 hover:opacity-100 transition-opacity self-start"
                >
                    {{ $t("footer.phone1") }}
                </a>

                <a
                    href="tel:+989153383558"
                    dir="ltr"
                    class="text-sm opacity-70 hover:opacity-100 transition-opacity self-start"
                >
                    {{ $t("footer.phone2") }}
                </a>

                <a
                    href="#contact"
                    class="text-sm opacity-70 hover:opacity-100 transition-opacity"
                >
                    {{ $t("footer.sendMessage") }}
                </a>
            </div>

            <div class="flex flex-col gap-3">
                <h3 class="font-bold text-lg">
                    {{ $t("footer.socialTitle") }}
                </h3>

                <a :href="$t('footer.socialLinks.instagram')" target="_blank" rel="noopener noreferrer"
                   class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.instagram") }}
                </a>

                <a :href="$t('footer.socialLinks.telegram')" target="_blank" rel="noopener noreferrer"
                   class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.telegram") }}
                </a>

                <a :href="$t('footer.socialLinks.whatsapp')" target="_blank" rel="noopener noreferrer"
                   class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.whatsapp") }}
                </a>
            </div>

            <div class="flex flex-col gap-3">
                <h3 class="font-bold text-lg">
                    {{ $t("footer.domesticTitle") }}
                </h3>

                <a :href="$t('footer.socialLinks.eitaa')" target="_blank" rel="noopener noreferrer"
                   class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.eitaa") }}
                </a>

                <a :href="$t('footer.socialLinks.rubika')" target="_blank" rel="noopener noreferrer"
                   class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.rubika") }}
                </a>

                <a :href="$t('footer.socialLinks.bale')" target="_blank" rel="noopener noreferrer"
                   class="text-sm opacity-70 hover:opacity-100">
                    {{ $t("footer.bale") }}
                </a>
            </div>

      </div>

      <Separator class="my-4" />
        <section class="text-left max-w-fit text-primary text-sm">
            <h3>
                {{ $t("footer.credit") }}
                <a
                    href="https://wa.me/989374912895?s=p"
                    class="text-white  transition-colors underline "
                >
                    {{ $t("footer.webDeveloper") }}
                </a>

            </h3>
        </section>
    </div>
  </footer>
</template>
