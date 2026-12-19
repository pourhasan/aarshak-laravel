<script lang="ts" setup>
import { ref } from "vue";

import { useColorMode } from "@vueuse/core";
const mode = useColorMode();
mode.value = "dark";

import {
  NavigationMenu,
  NavigationMenuItem,
  NavigationMenuLink,
  NavigationMenuList,
} from "@/components/ui/navigation-menu";
import {
  Sheet,
  SheetContent,
  SheetFooter,
  SheetHeader,
  SheetTitle,
  SheetTrigger,
} from "@/components/ui/sheet";

import { Button } from "@/components/ui/button";
import { Separator } from "@/components/ui/separator";
import { ChevronDown } from "lucide-vue-next";

//import GithubIcon from "@/icons/GithubIcon.vue";
import ToggleTheme from "./ToggleTheme.vue";
import { useI18n } from "vue-i18n";

interface RouteProps {
  href: string;
  label: string;
}


const routeList: RouteProps[] = [
    {
        href: "#brands",
        label: "nav.products",
    },
    {
        href: "#projects",
        label: "nav.projects",
    },
    {
        href: "#join-us",
        label: "nav.joinUs",
    },
    {
        href: "#team",
        label: "nav.team",
    },
    {
        href: "#about",
        label: "nav.about",
    },
    {
        href: "#contact",
        label: "nav.contact",
    },
    {
        href: "#faq",
        label: "nav.faq",
    },
];


const isOpen = ref<boolean>(false);
const { locale } = useI18n();

const isLanguageMenuOpen = ref(false);

const changeLanguage = (language: "fa" | "en") => {
    locale.value = language;

    localStorage.setItem("locale", language);

    document.documentElement.lang = language;
    document.documentElement.dir = language === "fa" ? "rtl" : "ltr";

    isLanguageMenuOpen.value = false;
};
</script>

<template>
  <header
    :class="{
      'shadow-light': mode === 'light',
      'shadow-dark': mode === 'dark',
      'w-full fixed top-0 left-0 right-0 z-[100] flex justify-between items-center px-10 py-3 bg-[#0B1730]/45 backdrop-blur-sm shadow-none': true,
    }"
  >
    <a
      href="/"
      class="font-bold text-lg flex items-center"
    >
      <img src="/arshak-logo.png" alt="Arshak"
           class="h-12 w-12 object-contain scale-150">
      </a>
    <!-- Mobile -->
    <div class="flex items-center lg:hidden ">
      <Sheet v-model:open="isOpen">
        <SheetTrigger as-child>
          <Menu
            @click="isOpen = true"
            class="cursor-pointer"
          />
        </SheetTrigger>

        <SheetContent
          side="left"
          class="flex flex-col justify-between rounded-tr-2xl rounded-br-2xl bg-card"
        >
          <div>
            <SheetHeader class="mb-4 ml-4">
              <SheetTitle class="flex items-center">
                <a
                  href="/"
                  class="flex items-center"
                >
                    <img
                        src="/arshak-logo.png"
                        alt="Arshak"
                        class="h-12 w-auto object-contain scale-150"
                    />

                </a>
              </SheetTitle>
            </SheetHeader>

            <div class="flex flex-col gap-2">

              <Button
                v-for="{ href, label } in routeList"
                :key="label"
                as-child
                variant="ghost"
                class="justify-start text-xs rounded-lg px-3 py-2 transition-colors hover:bg-primary/10 hover:text-primary"
              >
                <a
                  @click="isOpen = false"
                  :href="href"
                >
                    {{ $t(label) }}
                </a>
              </Button>
            </div>
          </div>

          <SheetFooter class="flex-col sm:flex-col justify-start items-start">
            <Separator class="mb-2" />

            <ToggleTheme />
              <div class="relative mt-3">
                  <Button
                      variant="ghost"
                      size="icon"
                      @click="isLanguageMenuOpen = !isLanguageMenuOpen"
                      class="h-8 w-auto min-w-[64px] gap-1.5 rounded-lg border border-white/20 px-1 text-sm transition-colors hover:border-primary/50 hover:bg-primary/10 hover:text-primary"
                  >
                      <Globe class="size-4 shrink-0 stroke-[1.5]" />
                      <span class="text-[11px] font-normal tracking-wide">
      {{ locale.toUpperCase() }}
    </span>
                      <ChevronDown class="size-3.5 stroke-[2] text-muted-foreground" />
                  </Button>

                  <div
                      v-if="isLanguageMenuOpen"
                      class="absolute left-0 bottom-full z-50 w-20 pb-1"
                  >
                      <div class="rounded-lg border bg-card/70 backdrop-blur-md p-1 shadow-lg">
                          <button
                              @click="changeLanguage('fa')"
                              :class="locale === 'fa' ? 'text-primary font-bold bg-primary/20' : 'text-muted-foreground hover:text-primary'"
                              class="flex w-full items-center rounded-md px-1 py-1.5 text-[11px] transition-colors hover:bg-primary/10 mb-1"
                          >
                              Fa
                          </button>

                          <button
                              @click="changeLanguage('en')"
                              :class="locale === 'en' ? 'text-primary font-bold bg-primary/20' : 'text-muted-foreground hover:text-primary'"
                              class="flex w-full items-center rounded-md px-1 py-1.5 text-[11px] transition-colors hover:bg-primary/10"
                          >
                              En
                          </button>
                      </div>
                  </div>
              </div>
          </SheetFooter>
        </SheetContent>
      </Sheet>
    </div>

    <!-- Desktop -->
    <NavigationMenu class="hidden lg:block"  >
        <NavigationMenuList
            :dir="locale === 'fa' ? 'rtl' : 'ltr'"
            class="flex-row "
        >
        <NavigationMenuItem>
          <NavigationMenuLink asChild>
            <Button
              v-for="{ href, label } in routeList"
              :key="label"
              as-child
              variant="ghost"
              class="justify-start text-sm rounded-lg px-3 py-2 transition-colors hover:bg-primary/10 hover:text-primary"
            >
              <a :href="href">
                  {{ $t(label) }}
              </a>
            </Button>
          </NavigationMenuLink>
        </NavigationMenuItem>
      </NavigationMenuList>
    </NavigationMenu>

      <div  class="hidden lg:flex items-center gap-3">
          <div class="ltr:-mr-2 rtl:-ml-2">
            <ToggleTheme />
          </div>
          <div
            class="relative"
            @mouseenter="isLanguageMenuOpen = true"
            @mouseleave="isLanguageMenuOpen = false"
          >
              <Button
                  variant="ghost"
                  size="icon"
                  aria-label="Select language"
                  class="h-8 w-auto min-w-[64px] gap-1.5 rounded-lg border border-white/20 px-1 text-sm transition-colors hover:border-primary/50 hover:bg-primary/10 hover:text-primary"
              >
                  <Globe class="size-4 shrink-0 stroke-[1.5]" />
                  <span class="text-[11px] font-normal tracking-wide">
                        {{ locale.toUpperCase() }}
                  </span>
                  <ChevronDown class="size-3.5 stroke-[2] text-muted-foreground" />
              </Button>

            <div
                v-if="isLanguageMenuOpen"
                class="absolute right-1 top-full z-50 w-20 pt-1"
            >
                <div class="rounded-lg border bg-card/70 backdrop-blur-md p-1 shadow-lg">
                    <button
                        @click="changeLanguage('fa')"
                        :class="locale === 'fa' ? 'text-primary font-bold bg-primary/20' : 'text-muted-foreground hover:text-primary'"
                        class="flex w-full items-center gap-1 rounded-md px-1 py-1.5 text-[11px] transition-colors hover:bg-primary/10 mb-1"
                    >
                        <span class="font-['Vazirmatn']">Fa</span>
                    </button>

                    <button
                        @click="changeLanguage('en')"
                        :class="locale === 'en' ? 'text-primary font-bold bg-primary/20' : 'text-muted-foreground hover:text-primary'"
                        class="flex w-full items-center gap-1 rounded-md px-1 py-1.5 text-[11px] transition-colors hover:bg-primary/10 mb-1"
                    >
                        <span>En</span>
                    </button>
                </div>
            </div>
        </div>

    </div>
  </header>
</template>

<style scoped>
.shadow-light {
  box-shadow: inset 0 0 5px rgba(0, 0, 0, 0.085);
}

.shadow-dark {
  box-shadow: inset 0 0 5px rgba(255, 255, 255, 0.141);
}
</style>
