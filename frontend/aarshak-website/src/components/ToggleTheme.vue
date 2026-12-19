<script setup lang="ts">
import { useColorMode } from "@vueuse/core";
const mode = useColorMode();
import { Button } from "@/components/ui/button";
import { Moon, Sun } from "lucide-vue-next";
</script>

<template>
    <Button
        @click="mode = mode === 'dark' ? 'light' : 'dark'"
        variant="ghost"
        class="h-8 w-auto gap-2 rounded-lg border border-white/20 px-1 transition-colors hover:border-primary/50 hover:bg-primary/10"
    >
      <Sun
          class="size-4 transition-colors"
          :class="mode === 'light' ? 'text-[#F5C76A]' : 'text-white/35'"
      />

      <Moon
          class="size-4 transition-colors"
          :class="mode === 'dark' ? 'text-[#F5C76A]' : 'text-white/35'"
      />
  </Button>
</template>
