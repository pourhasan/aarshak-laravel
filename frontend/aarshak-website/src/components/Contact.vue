<script setup lang="ts">
import { computed, reactive, ref } from "vue";
import { Button } from "./ui/button";
import { Card, CardHeader, CardContent, CardFooter } from "./ui/card";
import { Label } from "./ui/label";
import { Input } from "./ui/input";
import { Textarea } from "./ui/textarea";
import { Alert, AlertDescription, AlertTitle } from "@/components/ui/alert";
import { useI18n } from "vue-i18n";

import { AlertCircle, Building2, Phone, Mail, Clock } from "lucide-vue-next";

interface ContactFormeProps {
  firstName: string;
  lastName: string;
  email: string;
  subject: string;
  message: string;
}

const contactForm = reactive<ContactFormeProps>({
  firstName: "",
  lastName: "",
  email: "",
  subject: "",
  message: "",
});

const invalidInputForm = ref<boolean>(false);
const { tm } = useI18n();
const { locale } = useI18n()

const phones = computed(() => tm("contact.phone") as string[]);
const handleSubmit = () => {
  const { firstName, lastName, email, subject, message } = contactForm;
  console.log(contactForm);

  const mailToLink = `mailto:leomirandadev@gmail.com?subject=${subject}&body=Hello I am ${firstName} ${lastName}, my Email is ${email}. %0D%0A${message}`;

  window.location.href = mailToLink;
};
</script>

<template>
  <section
    id="contact"
    class="container py-24 sm:py-12"
  >
    <section class="grid grid-cols-1 md:grid-cols-2 gap-8">
      <div>
          <div class="mb-4">
              <h2 class="text-lg text-primary mb-2 tracking-wider">
                  {{ $t("contact.eyebrow") }}
              </h2>

              <h2 class="text-3xl md:text-4xl font-bold">
                  {{ $t("contact.title") }}
              </h2>
          </div>

          <p class="mb-8 text-muted-foreground lg:w-5/6">
              {{ $t("contact.description") }}
          </p>

          <div class="flex flex-col gap-4">

              <!-- Address -->
              <div>
                  <div class="flex gap-2 mb-1">
                      <Building2 />
                      <div class="font-bold">{{ $t("contact.addressTitle") }}</div>
                  </div>
                  <div>{{ $t("contact.address") }}</div>
              </div>

              <!-- Phone -->
              <div>
                  <div class="flex gap-2 mb-1">
                      <Phone />
                      <div class="font-bold">{{ $t("contact.phoneTitle") }}</div>
                  </div>
                  <a
                      v-for="phone in phones"
                      :key="phone"
                      :href="'tel:' + phone.replace(/\s/g, '')"
                      dir="ltr"
                      :class="locale === 'fa' ? 'block text-right' : 'block text-left'"
                  >
                      {{ phone }}
                  </a>
              </div>
              <!-- Email -->
              <div>
                  <div class="flex gap-2 mb-1">
                      <Mail />
                      <div class="font-bold">{{ $t("contact.emailTitle") }}</div>
                  </div>
                  <a
                      href="mailto:info@aarshak.ir"
                      dir="ltr"
                      class="hover:text-primary transition-colors"
                  >
                      {{ $t("contact.email") }}
                  </a>
              </div>

              <!-- Working Hours -->
              <div>
                  <div class="flex gap-2 mb-1">
                      <Clock />
                      <div class="font-bold">{{ $t("contact.workingHoursTitle") }}</div>
                  </div>
                  <div
                      v-for="(hour, index) in $tm('contact.workingHours')"
                      :key="index"
                  >
                      {{ hour }}
                  </div>
              </div>

          </div>
      </div>

      <!-- form -->
      <Card class="bg-muted/60 dark:bg-card">
        <CardHeader class="text-primary text-2xl"> </CardHeader>
        <CardContent>
          <form
            @submit.prevent="handleSubmit"
            class="grid gap-4"
          >
            <div class="flex flex-col md:flex-row gap-8">
              <div class="flex flex-col w-full gap-1.5">
                <Label for="first-name">{{ $t("contact.firstName") }}</Label>
                <Input
                  id="first-name"
                  type="text"
                  placeholder=""
                  v-model="contactForm.firstName"
                />
              </div>

              <div class="flex flex-col w-full gap-1.5">
                <Label for="last-name">{{ $t("contact.lastName") }}</Label>
                <Input
                  id="last-name"
                  type="text"
                  placeholder=""
                  v-model="contactForm.lastName"
                />
              </div>
            </div>

            <div class="flex flex-col gap-1.5">
              <Label for="email">{{ $t("contact.emailTitle") }}</Label>
              <Input
                id="email"
                type="email"
                placeholder="test@gmail.com"
                v-model="contactForm.email"
              />
            </div>

            <div class="flex flex-col gap-1.5">
              <Label for="subject">{{ $t("contact.subject") }}</Label>

                <Input
                    v-model="contactForm.subject"
                    :placeholder="$t('contact.subjectPlaceHolder')"
                    class="w-full"
                />
            </div>

            <div class="flex flex-col gap-1.5">
              <Label for="message">{{ $t("contact.messageTitle") }}</Label>
              <Textarea
                id="message"
                :placeholder="$t('contact.messagePlaceHolder')"
                rows="6"
                v-model="contactForm.message"
              />
            </div>

            <Alert
              v-if="invalidInputForm"
              variant="destructive"
            >
              <AlertCircle class="w-4 h-4" />
              <AlertTitle>Error</AlertTitle>
              <AlertDescription>
                There is an error in the form. Please check your input.
              </AlertDescription>
            </Alert>

            <Button class="mt-4">Send message</Button>
          </form>
        </CardContent>

        <CardFooter></CardFooter>
      </Card>
    </section>
  </section>
</template>
