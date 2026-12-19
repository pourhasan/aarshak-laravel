<script setup lang="ts">
import {
  Accordion,
  AccordionContent,
  AccordionItem,
  AccordionTrigger,
} from "@/components/ui/accordion";

interface FAQProps {
  question: string;
  answer: string;
  value: string;
}

import { useI18n } from "vue-i18n";
import { computed } from "vue";

const { tm } = useI18n();

const FAQList = computed(() => tm("faq.items") as FAQProps[]);

</script>

<template>
  <section
    id="faq"
    class="container md:w-[700px] mt-10 py-24 sm:py-16"
  >
      <div class="text-center mb-8">
          <h2 class="text-lg text-primary mb-2 tracking-wider">
              {{ $t("faq.eyebrow") }}
          </h2>

          <h2 class="text-3xl md:text-4xl font-bold">
              {{ $t("faq.title") }}
          </h2>
      </div>

    <Accordion
      type="single"
      collapsible
      class="AccordionRoot"
    >
      <AccordionItem
        v-for="{ question, answer, value } in FAQList"
        :key="value"
        :value="value"
      >
        <AccordionTrigger class="text-left"> {{ question }} </AccordionTrigger>

        <AccordionContent>{{ answer }}</AccordionContent>
      </AccordionItem>
    </Accordion>

      <h3 class="font-medium mt-4 text-sm ">
          {{ $t("faq.moreQuestions") }}
          <a
              href="#contact"
              class="underline text-primary hover:text-primary/80 transition-colors"
          >
              {{ $t("faq.contactUs") }}
          </a>
      </h3>
  </section>
</template>
